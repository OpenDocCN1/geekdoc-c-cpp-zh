```
element.style.backgroundColor = "gray";
}
return;
}
```

When a style property value is retrieved, the specified value for the property is returned. If no property is specified for the style property, the empty string will be returned as its value, even if the property has some other actual value (obtained through inheritance or as an initial value, for example). Because of this, we included a style attribute on the td element, so that the first time changelight() is called on the element, the element.style.backgroundColor property will have a nonempty value.

In DOM2, the style object also supplies a getPropertyValue() method (again, not supported in IE6) that complements the setProperty() method just described. Thus, in Mozilla 1.4 and other browsers supporting this aspect of DOM2, a valid alternative to the if statement in the changelight function is

```
if (element.style.getPropertyValue("background-color") == "gray") {
```

DOM Level 2 also specifies a number of methods and objects that can be used to operate on style sheets, rather than on the style associated with an individual element. See the DOM Level 2 Style specification [W3C-DOM-2-STYLE] for details.

# 5.5 The Document Tree

Recall that the elements of a syntactically correct HTML or XML document form a tree structure. For example, in a Strict XHTML 1.0 document, the html element is the root of the document tree and has child elements head and body (the root may also have additional child elements representing any white space included within its content). The Document Object Model makes this tree of elements accessible to JavaScript programs. This section focuses on DOM2 support for document tree access and modification within a browser that has loaded an HTML document.

# 5.5.1 Node Object

The document tree accessible to JavaScript programs running within a DOM2-compliant browser consists of a variety of node types. Some nodes of the tree are JavaScript objects corresponding to HTML elements such as html or body. Other nodes may contain text representing the content of an element or the white space between elements. Yet other nodes may represent the text of HTML comments. There is even a node representing the document type declaration. Each of these types of nodes is represented by instances of a particular host object. For example, document elements are represented by instances of a host object named Element, while text and interelement white space are represented by instances of the Text host object. In order to simplify the definition of these various host objects, the DOM defines a generic Node host object that contains properties that are also part of any object that might be found in the document tree, including Element, Text, and several other host objects. Some of the key properties of the Node object are given in Table 5.2, Table 5.3, and Table 5.4. (IE6 does not provide the Node object, so