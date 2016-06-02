# Encodings

There are 3 types of packs:

1. **Bitmap Pack**, a fixed-width encoding where each bit represents a distinct 'possibility'
2. **Integer Pack**, where possibilities are encoded as integers.
3. **Existence Pack**, which specify the range of guid's in the pack.

Packs must have an integral byte length (i.e., length % 8 === 0). If there are unused bits, place 0's at the end.

## 1\. Bitmap pack: fixed length sequence of binaries

In a bitmap pack, each bit represents a binary _possibility_. To pack a single item:

1. Allocate an array of bits with length equal to number of possibilities.
2. Find corresponding index for item value in the array of possibilities
3. Set the corresponding bits to 1

The bitmap pack of the data for a single item can thus be thought of as a **fixed length series of binaries**, set to on/off according to the binary state of the possibility.

For example, a `content` attribute with three possibilities: `prerender`, `screenshot`, and `thumbnail`. Here's how different values would encode:

| Data                                   | Bitmap encoding |
|:---------------------------------------|:----------------|
| `prerender`                            | `100`           |
| `screenshot`                           | `010`           |
| `thumbnail`                            | `001`           |
| `prerender`, `thumbnail`               | `101`           |
| `prerender`, `screenshot`, `thumbnail` | `111`           |

## 2\. Integer pack: variable length sequence of indices

To understand integer packs, we introduce the concept of the "choice" of a possibility, which means that possibility is true. An item might include all `n` individual possibilities, but only the included number `c` are actual choices. For example, for a the `n = 3` possibilities in our content example, an item could have just one choice (`c = 1`), or three choices (`c = 3`)

In an integer pack of single item, an occurrence (or 'choice') of a possibility is encoded as that possibility's index in the possibilities array.

The integer pack of the data for a single item can thus be thought of as **variable length series of indices**, where a true value for a possibility is encoded as in index. Length is variable because if a possibility is not true, unlike bitmap packs, it's ignored.

The size of the pack is determined as follows. Rather than using standard 8-bit integer's, the size of the integer is scaled to

```javascript
 Math.ceil(Math.log(possibilities.length + 1))
```

which is the minimum bit length required to represent the maximum number of choices plus the (implicit) `null` option. We call this `bit_window_width`.

If multiple choices are possible for each item, the `item_window_width` is equal to the `num_choices * bit_window_width`.

Our `content` example would require a 2-bit integer since there are 4 choices: `prerender`, `screenshot`, `thumbnail`, and an implicit null. Here's a comparison of how values would encode:

| Data Items                             | Bitmap encoding | Integer encoding |
|:---------------------------------------|:----------------|:-----------------|
| `prerender`                            | `100`           | `01` (1)         |
| `screenshot`                           | `010`           | `10` (2)         |
| `thumbnail`                            | `001`           | `11` (3)         |
| `prerender`, `thumbnail`               | `101`           | `0111` (1,3)     |
| `prerender`, `screenshot`, `thumbnail` | `111`           | `011011` (1,2,3) |
| `null`                                 | `000`           | `00` (0)         |

## When to use bitmap pack vs integer pack

The obvious question: when to use a bitmap pack and when to use an integer pack? Most generally, when the number of choices is low relative to the number of possibilities, favor integer packs. Imagine that in our `content` example we limit items to a single choice. From the above table,<br>
in a _Bitmap Pack_, `prerender` encodes as 3 bits: `100`.<br>
in an _Integer Pack_, `prerender` is represented as `01`.

Formally, the decision is:

> **Prefer an _integer pack_ to a _bitmap pack_ if**

> ```javascript
>   max_choices * Math.log(possibilities.length)) < possibilities.length
> ```

> where,

> - `max_choices` is the maximum `c` choices permitted
> - `possibilities.length` is the total `n` possibilities available

For example, if only 1 choice is permitted (`max_choices = 1`) from the 3 content possibilities, the truth of the test prescribes the use of integer packs:

> ```javascript
> 1 * Math.log(3) < 3
> 1.01 < 3
> ```

But, if 3 choices from the 3 possibilities are permitted, the failing test indicates the choice of bitmap packs.

> ```javascript
> 3 * Math.log(3) < 3
> 3.03 < 3
> ```

### Conclusions:

There are 3 general cases in which to choose.

1. For the prototypical "choose 1 only from than 1" case, use bitmap packs:

  > ```javascript
  > 1 * Math.log(128) < 128
  > 4.85 < 128
  > ```

2. For the prototypical "choose as many as you want" case, use integer packs:

  > ```javascript
  > 7 * Math.log(7) < 7
  > 1.95 < 7
  > ```

3. For the more subtle "choose any number up to all possibilities" case, the test must be performed. As previously stated, the lower the number of choices relative to the number of possibilities, the more likely the test will indicate integer packs. In the case of "choose 3 of 7", integer packs are still favored:

  > ```javascript
  > 3 * Math.log(7) < 7
  > 5.84 < 7
  > ```

However, at "choose 4 of 7", we hit the crossover to the use of bitmap packs set

> ```javascript
> 4 * Math.log(7) < 7
> 7.78 < 7
> ```

## 3\. Existence pack

The _Existence Pack_ is an encoding of the `guid's` included in a pack.

This could be represented as a bitmap array, with a bit flipped to true for each guid. But since guid spaces are often contiguous, the size of the pack can be dramatically reduced by with control codes for large gaps ("skips") or big blocks ("runs").

The _Existence Pack_ is a series of blocks that each begin with an 8-bit control code. Currently there are three codes:

| code                            | Binary representation |
|:--------------------------------|:----------------------|
| bitmap (literal representation) | `00000000`            |
| skip                            | `00000001`            |
| run                             | `00000010`            |

### bitmap blocks

Each bit in the bitmap represents a literal true (guid exists at this index) or false (guid does not exist) value.

The bitmap is always packed into an even number of bytes. If the bitmap does not completely fill its last byte, these bits are considered "remainder bits".

The length of the bitmap and its remainder are encoded before the data:

- 8-bit control code (`00000000`)
- 32-bit int, number of full bytes to include (does not include any remainder)
- 8-bit int, number of remainder bits
- bitmap

### skip blocks

If there is a large gap in guid's, encode:

- 8-bit control code (`00000001`)
- 32-bit integer representing number of guid's to skip

For example,

```
00000001 00000000 00000000 00000000 01100100
```

tells the client to skip 100 guid's. This is only space-efficient if the skip is greater than 40.

### run

If there is a large contiguous block of guid's, encode:

- 8-bit control code (`00000010`)
- 32-bit integer representing number of guid's in the run

For example,

```
00000010 00000000 00000000 00000000 01100100
```

tells the client keep 100 guid's.

### A complete example

To encode the existence of:

```json
[0,1,2,3,6,10,12,14,16,17,18,19,20,21,22,23,25,31,32,97]
```

We produce:

```
    00000000 00000000 00000000 00000000 00000100 00000001
    11110010 00101010 11111111 01000001 10000000 00000001
    00000000 00000000 00000000 01000000 00000000 00000000
    00000000 00000000 00000000 00000001 10000000
```

Full breakdown:

```
| KEEP CODE | 32-bit uint (keep 4 bytes)          |
  00000000    00000000 00000000 00000000 00000100

| 8bit uint (1 bit remainder) |
  00000001

| 4-byte + 1 bit existence bitmap (0,1,2,3,6,10,12,14,16,17,18,19,20,21,22,23,25,31,32,97)
  11110010 00101010 11111111 01000001 1|

| Right padding |
  0000000

| SKIP CODE | 32-bit uint - number of guid's to skip (skip 33-96) |
  00000001    00000000 00000000 00000000 01000000

| KEEP CODE | 32-bit uint (keep 0 bytes)          |
  00000000    00000000 00000000 00000000 00000000

| 8bit uint (1 bit remainder) |
  00000001

| 1-bit existence bitmap (98) |
  1

| Right padding |
  0000000
```
