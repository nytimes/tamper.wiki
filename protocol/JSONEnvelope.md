Clients expect Tamper data to be presented in a JSON envelope.<br />Here's the minimum required data:

```json
{
  "existence" : {
    "encoding" : "existence",
    "pack" : "..."
  },
  "attributes" : []
}
```

  * `existence` is mandatory, data cannot be unpacked without knowing the guid range
  * `attributes` is a combined list of attrs on each object.  They may be categorical, integer- or bitmap-encoded data, or they could describe attributes that should be buffered by Pourover.
  * The order of `attributes` is not significant to the client.


### Packed Attributes

Regardless of encoding, every packed attribute must include a core set of data:

```json
{
    "attr_name": "photo_bucket",
    "encoding": "integer", // or "bitmap"
    "possibilities": [
        "inbox",
        "accepted",
        "rejected"
    ],
    "max_choices": 1,
    "pack": "...", // base64-encoded pack data
    "item_window_width": 2,
    "bit_window_width": 2
}

```

Additional keys can be merged in if it's useful to your application (e.g. a "display_name").  Clients will ignore these.


### Buffered Attributes

Buffered attributes can be specified by including an element with just an `attr_name`:


```json
{
    "attr_name": "submission_impact"
}
```