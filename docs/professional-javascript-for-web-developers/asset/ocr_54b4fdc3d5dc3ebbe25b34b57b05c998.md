For example, to make the document mode behave as it would in Internet Explorer 7, you can use the following:

```
<meta http-equiv="X-UA-Compatible" content="IE=EmulateIE7">
```

Whereas to force Internet Explorer 7 standards mode regardless of doctype, use this:

```
<meta http-equiv="X-UA-Compatible" content="IE=7">
```

You are not required to have an X-UA-Compatible field set on pages. By default, the browser uses the doctype to determine if the document mode should be the best available standards mode or quirks mode.

You can determine the document mode for a given page using the `document.documentMode` property, a new feature in Internet Explorer 8, which returns the version of the document mode being used (in version 9, the values can be 5, 7, 8, or 9):

```
var mode = document.documentMode;
```

Using this property can give you a hint as to how the page is going to behave. This property is available in all document modes.

# ## The children Property

The differences in how Internet Explorer prior to version 9 and other browsers interpret white space in text nodes led to the creation of the `children` property. The `children` property is an `HTMLCollection` that contains only an element's child nodes that are also elements. Otherwise, the `children` property is the same as `childNodes` and may contain the same items when an element has only elements as children. The `children` property is accessed as follows:

```
var childCount = element.children.length;
var firstChild = element.children[0];
```

The `children` collection is supported in Internet Explorer 5, Firefox 3.5, Safari 2 (buggy), Safari 3 (complete), Opera 8, and Chrome (all versions). Internet Explorer 8 and earlier also return comments in the `children` collection (while Internet Explorer 9 and later do not).

# ## The contains() Method

It's often necessary to determine if a given node is a descendant of another. Internet Explorer first introduced the `contains()` method as a way of providing this information without necessitating a walk up the DOM document tree. The `contains()` method is called on the ancestor node from which the search should begin and accepts a single argument, which is the suspected descendant node. If the node exists as a descendant of the root node, the method returns `true`; otherwise it returns `false`. Here is an example:

```
alert(document.documentElement.contains(document.body)); //true
```