Whenever a prefix isn't assigned as part of the Namespace object, its prefix property is set to undefined. To create a default namespace, you should set the prefix to an empty string.

If an XML literal contains a namespace or if an XML string containing namespace information is parsed via the XML constructor, a Namespace object is created automatically. You can then retrieve a reference to the Namespace object by using the namespace() method and specifying the prefix.

Consider the following example:

![](bbox=[0.105, 0.24, 0.185, 0.305])

```
var xml = <<row:root xmlns:wrox="http://www.wrox.com/">
    <wrox:message>Hello World!</wrox:message>
</wrox:root>>;

var wrox = xml.namespace("wrox");
alert(wrox.uri);
alert(wrox.prefix);
```

NamespaceTypeExample02.htm

In this example, an XML fragment containing a namespace is created as an XML literal. The Namespace object from the wrox namespace can be retrieved via namespace("wrox"), after which point you can access the uri and prefix properties. If the XML fragment has a default namespace, that can be retrieved by passing an empty string into the namespace() method.

The toString() method for a Namespace object always returns the namespace URI.

# # The QName Type

The QName type represents qualified names of XML objects, which are the combination of a namespace and a local name. You can create a new QName object manually using the QName constructor and passing in either a name or a Namespace object and a name, as shown here:

```
var wrox = new Namespace("wrox", "http://www.wrox.com/");
var wroxMessage = new QName(wrox, "message"); //represents "wrox:message"
```

QNameTypeExample01.htm

After the object is created, it has two properties that can be accessed: uri and localName. The uri property returns the URI of the namespace specified when the object is created (or an empty string if no namespace is specified), and the localName property returns the local name part of the qualified name, as the following example shows:

```
alert(wroxMessage.uri);    //"http://www.wrox.com/"
alert(wroxMessage.localName); //"message"
```

QNameTypeExample01.htm

These properties are read-only and cause an error if you try to change their values. The QName object overrides the toString() object to return a string in the form uri:localName, such as "http://www.wrox.com/:message" in the previous example.