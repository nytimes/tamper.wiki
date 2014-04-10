Clients expect Tamper data to be presented in a JSON envelope.  Here's the minimum required data:


```
{
  "existence" : {
    "encoding" : "existence",
    "pack" : "..."
  },
  "attributes" : []
}
```json