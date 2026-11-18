Then you need to set up two event handlers: one to clear the field's value on focus, and another to replace the placeholder value on blur if the form control's value is still an empty string. If you do this trick, make sure that the value of your placeholder attribute isn't one that users might actually enter, or alternatively use the "e.g." precursor to indicate that the placeholder is an example and not a valid value. Additionally, remember to clear the faux placeholder when the form is sub- mitted. Otherwise, you'll have lots of "(XXX) XXX-XXXX" submissions!

Let's look at a sample JavaScript snippet to progressively enhance our form elements using the placeholder attribute.

Here's our placeholder polyfill:

```
<script>
  // check if supported
  if (!Modernizr.input.placeholder) {
    // get all the form controls with the placeholder attribute
    var fcToCheck = document.querySelectorAll("*[placeholder]"),
      frmsToCheck = document.querySelectorAll("form"),
      i, count;
    // loop through form controls with placeholder attribute,
    // copy placeholder value into value, clearing on focus and
    // resetting, if empty, on blur
    for (var i = 0, count = fcToCheck.length; i < count; i++) {
      if (fcToCheck[i].value == "") {
        fcToCheck[i].value = fcToCheck[i].getAttribute("placeholder");
        fcToCheck[i].classList.add("placeholder");
        fcToCheck[i].addEventListener("focus", function() {
          if (this.value == this.getAttribute("placeholder")) {
            this.value = "";
            this.classList.remove("placeholder");
          }
        });
        fcToCheck[i].addEventListener("blur", function() {
          if (this.value == "") {
            this.value = this.getAttribute("placeholder");
            this.classList.add("placeholder");
          }
        });
      }
    }
  }
</script>
```