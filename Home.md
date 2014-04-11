### What is Tamper?

Tamper is a serialization protocol for categorical data.  It achieves high compression ratios by finding the smallest possible binary representation for each category.

Take, for example, a binary attribute.  In naïve JSON we would represent this as a boolean:

```json
{
  "guid" : 1,
  "edpick" : true
},
{
  "guid" : 1,
  "edpick" : false
}
```

Each value is 4-5 bytes; including punctiation 27 bytes are required.

But in binary we could express the same data as `10`, or 0.25 bytes!

Most modern web infrastructure gzips server output, which dramatically reduces the footprint of repetitive JSON elements.  But because gzip works by [writing backreferences to previous symbols](http://en.wikipedia.org/wiki/DEFLATE], its representation is often larger than a direct binary encoding.

Tamper is intended as a companion to pourover.js, but can be used independently.


### How do I get started?

You'll need:

  1. an encoder to write the TamperPack (available for [Ruby](RubyEncoder), and soon Go)
  2. the [javascript client](JavascriptClient).