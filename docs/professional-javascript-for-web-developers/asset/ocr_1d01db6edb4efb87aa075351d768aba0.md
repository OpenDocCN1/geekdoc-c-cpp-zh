# Changes to Document

The Document type is changed in DOM Level 2 to include the following namespace-specific methods:

+   > createElementNS(namespaceURI, tagName) — Creates a new element with the given tagName as part of the namespace indicated by namespaceURI.
+   > createAttributeNS(namespaceURI, attributeName) — Creates a new attribute node as part of the namespace indicated by namespaceURI.
+   > getElementsByTagNameNS(namespaceURI, tagName) — Returns a NodeList of elements with the given tagName that are also a part of the namespace indicated by namespaceURI.

These methods are used by passing in the namespace URI of the namespace to use (not the namespace prefix), as shown in the following example.

```
// create a new SVG element
var svg = document.createElementNS("http://www.w3.org/2000/svg", "svg");
//create new attribute for a random namespace
var att = document.createAttributeNS("http://www.somewhere.com", "random");
//get all XHTML elements
var elems = document.getElementsByTagNameNS("http://www.w3.org/1999/xhtml", "*");
```

The namespace-specific methods are necessary only when there are two or more namespaces in a given document.

# Changes to Element

The changes to Element in DOM Level 2 Core are mostly related to attributes. The following new methods are introduced:

+   > getAttributeNS(namespaceURI, localName) — Gets the attribute from the namespace represented by namespaceURI and with a name of localName.
+   > getAttributeNodeNS(namespaceURI, localName) — Gets the attribute node from the namespace represented by namespaceURI and with a name of localName.
+   > getElementsByTagNameNS(namespaceURI, tagName) — Returns a NodeList of descendent elements with the given tagName that are also a part of the namespace indicated by namespaceURI.
+   > hasAttributeNS(namespaceURI, localName) — Determines if the element has an attribute from the namespace represented by namespaceURI and with a name of localName. Note: DOM Level 2 Core also adds a hasAttribute() method for use without namespaces.
+   > removeAttributeNS(namespaceURI, localName) — Removes the attribute from the namespace represented by namespaceURI and with a name of localName.