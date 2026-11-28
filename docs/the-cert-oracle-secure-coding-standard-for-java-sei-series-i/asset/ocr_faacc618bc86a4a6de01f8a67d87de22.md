```
// ...
}
return (factory);
}
```

The underlying problem is that the newInstance() method is being invoked on behalf of a web application's class loader, the WebappClassLoader, and it loads classes before Tomcat has loaded all the classes it needs. If a web application has loaded its own Trojan javac.xml.parsers.SAXParserFactory, when Tomcat tries to access a SAXParserFactory, it accesses the Trojan SaxParserFactory installed by the web application rather than the standard Java SAXParserFactory that Tomcat depends on.

# Compliant Solution (Tomcat)

In this compliant solution, Tomcat initializes the SAXParserFactory when it creates the DIGester. This guarantees that the SAXParserFactory is constructed using the container's class loader rather than the WebappClassLoader.

The webDIGester is also declared final. This prevents any subclasses from assigning a new object reference to webDIGester. (See rule OBJ10-J for more information.) It also prevents a race condition where another thread could access webDIGester before it is fully initialized. (See rule OBJ11-J for more information.)

```
protected static final DIGester webDIGester = init();
protected DIGester init() {
    DIGester digester = createWebDIGester();
    // Does not use the context ClassLoader at initialization
    digester.getParser();
    return digester;
}
```

Even if the Tomcat server continues to use the WebappClassLoader to create the parser instance when attempting to process the web.xml and other files, the explicit call to getParser() in init() ensures that the default parser has been set during prior initialization and cannot be replaced. Because this is a one-time setting, future attempts to change the parser are futile.

Note that the Class.newInstance() method requires the class to contain a no-argument constructor. If this requirement is not satisfied, a runtime exception results, which indirectly prevents a security breach.