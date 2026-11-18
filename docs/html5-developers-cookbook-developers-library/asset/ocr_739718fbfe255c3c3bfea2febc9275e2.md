```
```javascript
$(function(){
  function inputSupport() {
    var input = document.createElement("input");
    input.setAttribute("type", "date");
    var val = (input.type == "text");
    delete input;
    return val;
  }

  if (!inputSupport() || !$.browser.webkit) {
    /*alert("The date input type is not supported");*/
    $("input[type=date]").datepicker({
🖊 Specification
      dateFormat: 'yy-mm-dd' // this format is the same format as in the HTML5
    }))
  }
});
</script>
</head>
<body>
<form>
<label for="date">What date do you leave?</label> <input required type="date"
id="date" name="date" />
<input type="submit" value="Submit" />
</form>
</body>
</html>
```
```

The eagle-eyed among you will have noticed the following bit of JavaScript:
($.browser.webkit). We have included this in Listing 3.5 because, frustratingly,
WebKit browsers do detect <input type="date">, but at the moment, they do not
do anything with it. The same thing happens with the input types email, number,
tel, and url. So, that little bit of JavaScript makes sure the jQuery calendar widget
works in Safari and Chrome. We hope soon these WebKit-based browsers will do
something awesome with these input types by default so we can do away with the
browser detection code.

The JavaScript code in Listing 3.5 deals only with detecting date type support. If
you have other types to detect, you may want to tweak the previous code so you can
test several input types. For example, see Listing 3.6.

# Listing 3.6 Detecting Different Input Types

```
```javascript
$(function(){
  function input(inputType) {
    var input = document.createElement("input");
    input.setAttribute("type", inputType);
```
```