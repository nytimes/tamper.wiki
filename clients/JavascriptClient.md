### Quick Start

```bash
wget https://raw.githubusercontent.com/NYTimes/tamper/master/clients/js/dist/tamper-1.0.2.js
```

```html
<!-- load underscore -->
<script src="//cdnjs.cloudflare.com/ajax/libs/underscore.js/1.6.0/underscore-min.js"></script>
<!-- load jquery -->
<script src="http://code.jquery.com/jquery-latest.js"></script>
<!-- load tamper -->
<script src="tamper.js"></script>


<script>
$.ajax("/tamper_pack.js", {
       success: function(data) {
          window.data = Tamper.unpackData(data);
       }});
</script>
```