Notice that this class assumes that the qName argument to both startElement() and endElement() is nonempty, which can be guaranteed by ensuring that the namespace-prefixes SAX feature is enabled as described earlier in this section.

Earlier, we learned that a SAXException is thrown when the parser is given an XML document that is not well formed. If a validating parser reads an XML document and a validation error is detected (such as the wrong content for an element), then the parser will call the error() method of the event handling class (the subclass of DefaultHandler passed to setContentHandler()). This method has the signature:

```
public void error(SAXParseException spe) throws SAXParseException {...}
```

where SAXParseException is a subclass of SAXException discussed in the following. The default error() method supplied by DefaultHandler does nothing. A simple way to cause the parser to throw an exception when a validation error occurs is to override the default method with one that throws its argument:

```
public void error(SAXParseException spe) throws SAXParseException {
    throw spe;
}
```

The parser will then throw this SAXParseException to the calling application.

If the application catches a SAXParseException (or casts a caught Exception or SAXException to SAXParseException), then it can obtain information on the approximate location within the XML document of the error by calling on the getLineNumber() and getColumnNumber() methods of SAXParseException. In addition, any SAXException object—including a SAXParseException—may wrap another Exception. If so, a call to getException() will return a nonnull value representing the wrapped Exception. If such a wrapped exception is present, it is generally more useful to call debugging aids such as printStackTrace() on this object rather than directly on the SAXException object. Thus, the following exception-handling code would be better in most applications than that shown in Figure 7.8:

```
catch (SAXParseException spe) {
    System.err.println("Parse error at line " +
    spe.getLineNumber() +
    ", character " +
    spe.getColumnNumber());
    if (spe.getException() != null) {
    spe.getException().printStackTrace();
    }
    else {
    spe.printStackTrace();
    }
}
catch (SAXException se) {
    if (se.getException() != null) {
    se.getException().printStackTrace();
    }
}
```