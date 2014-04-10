Currently Tamper supports three types of packs:
  
  * **ExistencePack**, used to specify the range of guids in the pack
  * **BitmapPack**, a fixed-width encoding where each bit represents a distinct possiblity
  * **IntegerPack**, where selected possibilities are encoded as integers


### General Notes

  * Packs must have an even byte length (i.e. length % 8 == 0).  If there is leftover space, encode 0s at the end of the pack.

### Bitmap pack

In a bitmap pack, each bit respresents a possibility.  To pack an item:

  1. Allocate an array of bits for the item.  Length should equal the number of possiblities.
  1. Find the index of the item's values in the array of possiblities
  2. Flip the corresponding bits to 1

Take for example a color attribute with three possibilities: red, black, and yellow.  Here's how different values would encode:

Data               | Bitmap encoding
-------------------|----------------
red                | `100`
black              | `010`
yellow             | `001`
red, yellow        | `101`
red, black, yellow | `111`


### Integer pack

In an integer pack, each choice is encoded as the value's index in the possibilities array.

Rather than using standard 8-bit ints, the size of the int is scaled to `log(possibilities.length + 1).ceil` &mdash; the minimal bit length required to represent the max possibility plus a null option.  This is called the `bit_window_width`.

If multiple choices are possible for each item, the `item_window_width` is equal to the `num_choices * bit_window_width`.

Our color example would require a 2-bit int since there are 4 choices: red, black, yellow, and an implicit null.  Here's a comparison of how values would encode:


Data               | Bitmap encoding | Integer Encoding
-------------------|-----------------|------------------
red                | `100`           | `01` (1)
black              | `010`           | `10` (2)
yellow             | `001`           | `11` (3)
red, yellow        | `101`           | `0111` (1,3)
red, black, yellow | `111`           | `011011` (1,2,3)
`null`             | `000`           | `00` (0)

When the number of choices is low relative to the number of possiblities, it's more efficent to use an Integer pack.  Imagine that in our color example we limit items to a single choice.

In a BitmapPack, red would encode as three bits: `100`.<br />But in a IntegerPack, red is represented as `01`.

IntegerPacks should be used when `max_choices * log(possibilities.length)) < possibilities.length`.


### Existence pack

The ExistencePack is a special encoding of the guids included in a pack.

This could be represented as a bitmap array, with a bit flipped to true for each guid.  But since guid spaces are often contiguous, the size of the pack can be dramatically reduced by with control codes for large gaps ("skips") or big blocks ("runs").

The ExistencePack is a series of blocks that each begin with an 8-bit control code.  Currently there are three codes:

code                            | Binary representation
--------------------------------|-----------------------
bitmap (literal representation) | `00000000`
skip                            | `00000001`
run                             | `00000010`


#### bitmap blocks

Each bit in the bitmap represents a literal true (guid exists at this index) or false (guid does not exist) value.

The bitmap is always packed into an even number of bytes.  If the bitmap does not completely fill its last byte, these bits are considered "remainder bits".

The length of the bitmap and its remainder are encoded before the data:

  * 8-bit control code (`00000000`)
  * 32-bit int, number of full bytes to include (does not include any remainder)
  * 8-bit  int, number of remaider bits
  * bitmap


#### skip blocks

If there is a large gap in guids, encode:

  * 8-bit control code (`00000001`)
  * 32-bit integer representing number of guids to skip


For example,

```
00000001 00000000 00000000 00000000 01100100

```

tells the client to skip 100 guids.  This is only space-efficient if the skip is greater than 40.


#### skip blocks

If there is a large continguous block of  guids, encode:

  * 8-bit control code (`00000010`)
  * 32-bit integer representing number of guids in the run


For example,

```
00000010 00000000 00000000 00000000 01100100

```

tells the client keep 100 guids.


#### A complete example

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

| SKIP CODE | 32-bit uint - number of guids to skip (skip 33-96) |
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