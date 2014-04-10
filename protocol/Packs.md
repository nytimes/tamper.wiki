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