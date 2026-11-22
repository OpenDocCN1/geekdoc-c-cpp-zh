Then the two dates are returned preceded by a copyright symbol:

```
return '&copy; ' + start + "- " + date
```

# How To Use It

To use this plug-in, pass it the starting year for the copyright and then assign the string it returns to an element in your document, as in the following example:

```
<span id='copyright'></span>
<script>
window.onload = function()
{
Html('copy', InsVars("This website is #1 MyWebProperties Inc",
RollingCopyright(2005)))
}
</script>
```

The HTML section creates a span that will be used to display the copyright message, and then the <script> section uses the InsVars( ) plug-in to insert the result of calling RollingCopyright( ) into a sentence, which is then assigned to the innerHTML property of the span.

# The Plug-in

```
function RollingCopyright(start)
{
var date = new Date()
date = date.getFullYear()
return '&copy; ' + start + "- " + date
}
```

# Alert()

The built-in JavaScript alert( ) function is great for help with debugging or for alerting users about something important. However, the function is a modal dialog, which means that it takes over the browser, preventing access to anything within it other than the alert window. What's worse, if a web page calls alert( ) in a loop it will effectively lock you out of the browser, even preventing you from closing it.

This plug-in provides a handy replacement for the function that is much more user friendly in that it is not modal, and all other parts of the browser remain accessible while it