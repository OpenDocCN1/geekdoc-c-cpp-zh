getElementsByTagName("parsererror") covers both cases. If any elements are returned by this method call, then an error has occurred and an alert is displayed. You could go one step further and extract the error information from the element as well.

# The XMLSerializer Type

As a companion to DOMParser, Firefox also introduced the XMLSerializer type to provide the reverse functionality: serializing a DOM document into an XML string. Since that time, the XMLSerializer has been adopted by Internet Explorer 9+, Opera, Chrome, and Safari.

To serialize a DOM document, you must create a new instance of XMLSerializer and then pass the document into the serializeToString() method, as in this example:

```
var serializer = new XMLSerializer();
var xml = serializer.serializeToString(xmldom);
alert(xml);
```

XMLSerializerExample01.htm

The value returned from serializeToString() is a string that is not pretty-printed, so it may be difficult to read with the naked eye.

The XMLSerializer is capable of serializing any valid DOM object, which includes individual nodes and HTML documents. When an HTML document is passed into serializeToString(), it is treated as an XML document, and so the resulting code is well-formed.

> If a non-DOM object is passed into the serializeToString() method, an error is thrown.

# XML in Internet Explorer 8 and Earlier

Internet Explorer was actually the first browser to implement native XML processing support, and it did so through the use of ActiveX objects. Microsoft created the MSXML library to provide desktop-application developers with XML processing capabilities, and instead of creating different objects for JavaScript, they just enabled access to the same objects through the browser.

In Chapter 8, you were introduced to the ActiveXObject type, which is used to instantiate ActiveX objects in JavaScript. An XML document instance is created using the ActiveXObject constructor and passing in the string identifier for the XML document version. There are six different XML document objects, as described here:

+   Microsoft.XMLDOM — Initial release with IE; should not be used.

+   MSXML2.DOMDocument — Updated version for scripting purposes but considered an emergency fallback only.

+   MSXML2.DOMDocument.3.0 — Lowest recommended version for JavaScript usage.