To select *Hello*, you can use the following code:

```
```
var range = document.body.createTextRange();
var found = range.findText("Hello");
```
```

![](bbox=[0.11, 0.14, 0.16, 0.2])

IERangeExample1.htm

After the second line of code, the text *"Hello"* is contained within the range. You can test this by using the range's text property (which returns the text contained in the range) or checking the returned value of `findText()` (), which is `true` if the text was found. Here is an example:

```
```
alert(found); //true
alert(range.text); //"Hello"
```
```

There is a second argument to `findText()` (), which is a number indicating the direction in which to continue searching. A negative number indicates that the search should go backward from the current position, whereas a positive number indicates that the search should go forward from the current position. So, to find the first two instances of *"Hello"* in the document, you can use the following code:

```
```
var found = range.findText("Hello");
var foundAgain = range.findText("Hello", 1);
```
```

The closest thing to the DOM's `selectNode()` in Internet Explorer is `moveToElementText()`, which accepts a DOM element as an argument and selects all of the element's text, including HTML tags. Here is an example:

```
```
var range = document.body.createTextRange();
var pl = document.getElementById("p1");
range.moveToElementText(pl);
```
```

IERangeExample2.htm

When HTML is contained in a text range, the `htmlText` property can be used to return the entire contents of the range, including HTML and text, as shown in this example:

```
```
alert(range.htmlText);
```
```

Ranges in Internet Explorer don't have any other properties that are dynamically updated as the range selection changes, although the `parentElement()` method behaves the same as the DOM's `commonAncestorContainer` property, as shown here:

```
```
var ancestor = range.parentElement();
```
```

The parent element always reflects the parent node for the text selection.

# ## Complex Selection in Internet Explorer Ranges

Complex ranges can be created in Internet Explorer by moving the range selection around in specific increments. This can be done using four methods: `move()`, `moveStart()`, `moveEnd()`, and