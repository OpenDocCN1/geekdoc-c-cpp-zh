
An existing document's doctype cannot be changed, so `createDocumentType()` is useful only when creating new documents, which can be done with `createDocument()`. This method accepts three arguments: the `namespaceURI` for the document element, the tag name of the document element, and the doctype for the new document. A new blank XML document can be created, as shown in the following example:

```
var doc = document.implementation.createDocument("*", "root", null);
```

This code creates a new document with no namespace and a document element of `<root>` with no doctype specified. To create an XHTML document, you can use the following code:

```
var doctype = document.implementation.createDocumentType("html",
    "-//W3C//DTD XHTML 1.0 Strict//EN",
    "http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd");

var doc = document.implementation.createDocument("http://www.w3.org/1999/xhtml",
    "html", doctype);
```

Here, a new XHTML document is created with the appropriate namespace and doctype. The document has only the document element `<html>`; everything else must be added.

The DOM Level 2 HTML module also adds a method called `createHTMLDocument()` to `document.implementation`. The purpose of this method is to create a complete HTML document, including the `<html>`, `<head>`, `<title>`, and `<body>` elements. This method accepts a single argument, which is the title of the newly created document (the string to go in the `<title>` element), and returns the new HTML document as follows:

![](img/aa3758c8bb399783ef1ddf650540c2c3_429_0.png)

```
var htmldoc = document.implementation.createHTMLDocument('New Doc');
alert(htmldoc.title);    //"New Doc"
alert(typeof htmldoc.body);    //"object"
```

CreateHTMLDocumentExample.htm

The object created from a call to `createHTMLDocument()` is an instance of the `HTMLDocument` type and so contains all of the properties and methods associated with it, including the `title` and `body` properties. This method is supported in Internet Explorer 9+, Firefox 4+, Safari, Chrome, and Opera.

## Changes to Node

The sole non-namespace-related change to the `Node` type is the addition of the `isSupported()` method. Like the `hasFeature()` method on `document.implementation` that was introduced in DOM Level 1, the `isSupported()` method indicates what the node is capable of doing. This method accepts the same two arguments: the feature name and the feature version. When the feature is implemented and is capable of being executed by the given node, `isSupported()` returns `true`. Here is an example:

```
if (document.body.isSupported("HTML*", "2.0")){
    //do something only possible using DOM Level 2 HTML
}
```

This method is of limited usefulness and falls victim to the same issues surrounding `hasFeature()` in that implementations get to decide whether to return true or false for each feature. Capability detection is a better approach for detecting whether or not a particular feature is available.

DOM Level 3 introduces two methods to help compare nodes: `isSameNode()` and `isEqualNode()`. Both methods accept a single node as an argument and return true if that node is the same as or equal to the reference node. Two nodes are the same when they reference the same object. Two nodes are equal when they are of the same type and have properties that are equal (nodeName, nodeValue, and so on), and their attributes and childNodes properties are equivalent (containing equivalent values in the same positions). Here is an example:

```
var div1 = document.createElement("div");
div1.setAttribute("class", "box");

var div2 = document.createElement("div");
div2.setAttribute("class", "box");

alert(div1.isSameNode(div1)); //true
alert(div1.isEqualNode(div2)); //true
alert(div1.isSameNode(div2)); //false
```

Here, two `<div>` elements are created with the same attributes. The two elements are equivalent to one another but are not the same.

DOM Level 3 also introduces methods for attaching additional data to DOM nodes. The `setUserData()` method assigns data to a node and accepts three arguments: the key to set, the actual data (which may be of any data type), and a handler function. You can assign data to a node using the following code:

```
document.body.setUserData("name", "Nicholas", function() {});
```

You can then retrieve the information using `getUserData()` and passing in the same key, as shown here:

```
var value = document.body.getUserData("name");
```

The handler function for `setUserData()` is called whenever the node with the data is cloned, removed, renamed, or imported into another document and gives you the opportunity to determine what should happen to the user data in each of those cases. The handler function accepts five arguments: a number indicating the type of operation (1 for clone, 2 for import, 3 for delete, or 4 for rename), the data key, the data value, the source node, and the destination node. The source node is null when the node is being deleted, and the destination node is null unless the node is being cloned. You can then determine how to store the data. Here is an example:

```
var div = document.createElement("div");
div.setUserData("name", "Nicholas", function(operation, key, value, src, dest){
    if (operation == 1){
        dest.setUserData(key, value, function() {});
    }
});

var newDiv = div.cloneNode(true);
alert(newDiv.getUserData("name")); //"Nicholas"
```

![](img/aa3758c8bb399783ef1ddf650540c2c3_430_0.png)

Here, a `<div>` element is created and has some data assigned to it, including some user data. When the element is cloned via `cloneNode()`, the handler function is called and the data is automatically assigned to the clone. When `getUserData()` is called on the clone, it returns the same value that was assigned to the original.

## Changes to Frames

Frames and iframes, represented by `HTMLFrameElement` and `HTMLIFrameElement`, respectively, have a new property in DOM Level 2 HTML called `contentDocument`. This property contains a pointer to the document object representing the contents of the frame. Prior to this, there was no way to retrieve the document object directly through the element; it was necessary to use the `frames` collection. This property can be used, as shown in the following example:

```
var iframe = document.getElementById('myframe');
var iframeDoc = iframe.contentDocument; //won't work in IE < 8
```

![](img/aa3758c8bb399783ef1ddf650540c2c3_431_0.png)

IframeElementExample.htm

The `contentDocument` property is an instance of `Document` and can be used just like any other HTML document, including all properties and methods. This property is supported in Opera, Firefox, Safari, and Chrome. Internet Explorer versions prior to 8 don't support `contentDocument` on frames but do support a property called `contentWindow` that returns the window object for the frame, which has a `document` property. So, to access the document object for an iframe in all four browsers, you can use the following code:

```
var iframe = document.getElementById('myframe');
var iframeDoc = iframe.contentDocument || iframe.contentWindow.document;
```

IframeElementExample2.htm

The `contentWindow` property is available in all browsers.

> Access to the document object of a frame or iframe is limited based on cross-domain security restrictions. If you are attempting to access the document object of a frame containing a page that is loaded from a different domain or subdomain, or with a different protocol, doing so will throw an error.

## STYLES

Styles are defined in HTML in three ways: including an external style sheet via the `<link>` element, defining inline styles using the `<style>` element, and defining element-specific styles using the `style` attribute. DOM Level 2 Styles provides an API around all three of these styling mechanisms. You can determine if the browser supports the DOM Level 2 CSS capabilities using the following code:

```
var supportsDOM2CSS = document.implementation.hasFeature("CSS2", "2.0");
var supportsDOM2CSS2 = document.implementation.hasFeature("CSS2", "2.0");
```
