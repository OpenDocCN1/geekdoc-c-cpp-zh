```
<div>
<p>Categories:</p>
<ul id="categories">
<li>Fetching...</li>
</ul>
</div>
<div>
<p>Books for sale:</p>
<ul id="books">
<li>Choose a category...</li>
</ul>
</div>
```

+   - Categories:
+     - Fetching...
+   - Books for sale:
+     - Choose a category...

# Example 12.21 Relevant HTML for fetching book XML data

Assume that the HTML page containing the code from Example 12.21 links to a JavaScript file. The rest of our discussion will center on the contents of that JavaScript file and how to fetch and display the XML category/book data using Ajax.

# The responseXML Property

XML data is fetched in JavaScript using Ajax, much like text data. The XMLHttpRequest object contains a responseXML property that is the key to processing XML data in JavaScript. The responseXML property is similar to responseText, but instead of representing the data as a long string, it represents it as a tree of linked objects. Specifically, the value of the responseXML property is an XML Document Object Model object that is the root of this tree. The way the XML DOM tree represents each tag and attribute in the XML data is similar to the way the HTML DOM tree represents all elements in a web page as seen in the DOM chapter.

The revised template for fetching and processing XML data is shown in Example 12.22. The steps are the same as when dealing with text data in Ajax, except that we refer to ajax.responseXML.

```
new Ajax.Request("URL",
{
method: "get",
onSuccess: name
});
function name(ajax) {
do something with ajax.responseXML;
}
```

# Example 12.22 Syntax template for processing XML data with Ajax