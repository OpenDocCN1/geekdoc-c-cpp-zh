restricted from accessing each other's JavaScript objects. If the `document.domain` value in each page is set to "wrox.com", the pages can then communicate.

A further restriction in the browser disallows tightening of the domain property once it has been loosened. This means you cannot set `document.domain` to "wrox.com" and then try to set it back to "p2p.wrox.com", because the latter would cause an error, as shown here:

```
//page from p2p.wrox.com
document.domain = "wrox.com"; //loosen - succeeds
document.domain = "p2p.wrox.com"; //tighten - error!
```

This restriction exists in all browsers but was implemented in Internet Explorer beginning with version 8.

# Locating Elements

Perhaps the most common DOM activity is to retrieve references to a specific element or sets of elements to perform certain operations. This capability is provided via a number of methods on the `document` object. The Document type provides two methods to this end: `getElementById()` and `getElementsByTagName()`.

The `getElementById()` method accepts a single argument — the ID of an element to retrieve — and returns the element if found, or `null` if an element with that ID doesn't exist. The ID must be an exact match, including character case, to the `id` attribute of an element on the page. Consider the following element:

```
<div id="myDiv">Some text</div>
```

This element can be retrieved using the following code:

```
var div = document.getElementById("myDiv"); //retrieve reference to the <div>
```

The following code, however, would return `null` in all browsers except Internet Explorer 7 and earlier:

```
var div = document.getElementById("myDiv"); //won't work (except in IE <= 7)
```

Internet Explorer prior to version 8 considered IDs to be case-insensitive, so "myDiv" and "mydiv" are considered to be the same element ID.

If there is more than one element with the same ID in a page, `getElementById()` returns the element that appears first in the document. Internet Explorer 7 and earlier add an interesting quirk to this, also returning form elements (`<input>`, `<textarea>`, `<button>`, and `<select>`) that have a `name` attribute matching the given ID. If one of these form elements has a `name` attribute equal to the specified ID, and it appears before an element with the given ID in the document, Internet Explorer returns the form element. Here's an example:

```
<input type="text" name="myElement" value="Text field">
<div id="myElement">A div</div>
```