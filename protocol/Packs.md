Currently Tamper supports three types of packs:
  
  * **ExistencePack**, used to specify the range of guids in the pack
  * **BitmapPack**, a fixed-width encoding where each bit represents a distinct possiblity
  * **IntegerPack**, where selected possibilities are encoded as integers


### General Notes

  * Packs must have an even byte length (i.e. length % 8 == 0).  If there is leftover space, encode 0s at the end of the pack.

### Bitmap pack

In the bitmap pack, each bit respresents a possibility.  To pack an item:

  1. Allocate an array of bits for the item.  Length should  equal  the number of possiblities.
  1. Find the index of the item's values in the array of possiblities
  2. Flip the corresponding bits to 1

Take for example a `color` attribute with three possibilities: red, black, and yellow.  Here's how different values would encode:

Data               | Bitmap encoding
-------------------|----------------
red                | `100`
black              | `010`
yellow             | `001`
red, yellow        | `101`
red, black, yellow | `111`
