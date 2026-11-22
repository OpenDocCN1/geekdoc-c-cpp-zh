Let's take a closer look at the code that produced these examples. First, in the <style> section of the script, an element with an ID of animateMe is defined as an absolutely positioned rectangle that is 100 pixels wide and 400 pixels high, with the upper-left corner of that rectangle positioned 100 pixels from the top and 100 pixels from the left edge of the browser. This rectangle has a red background and a 2-pixel solid black border, with an inside padding of 20 pixels on all sides.

```
#animateMe {
    position: absolute;
    top: 100px;
    left: 100px;
    width: 100px;
    height: 400px;
    border: 2px solid black;
    background-color: red;
    padding: 20px;
}
```

The first <script> element contains a link to the Google Code CDN, which stores the particular version of the jQuery library we are using in this script, jQuery 3.2.1:

```
<script
    src="http://ajax.googleapis.com/ajax/libs/jquery/3.2.1/jquery.min.js"
    type="text/javascript">
</script>
```

The magic happens in the next <script> element, which contains actual jQuery. First, ensure that the document is in a ready state by wrapping the primary commands in the $( ).ready() handler:

```
$( ).ready(function() {
    // more code goes here
});
```

Within the $( ).ready() handler is a chain of commands and callback functions that ensure these actions happen to any element with an ID of animateMe:

+   1. Use the text() method to place text within the element labeled “Changing shape....”
+   2. Over a period of 5000 milliseconds, use the animate() method to change the shape of the element to one that is 400 pixels wide and 200 pixels high.
+   3. When the shape change is complete, use the text() method to place text within the element labeled “Fading away....”
+   4. Over a period of 4000 milliseconds, use the fadeOut() method to cause the element to disappear from view.