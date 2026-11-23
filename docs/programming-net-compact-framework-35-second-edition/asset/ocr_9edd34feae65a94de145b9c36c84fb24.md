Once you have determined the type of data you need to read and write (such as binary, text, or XML), choose the appropriate object class for that data type, and you're on your way.

# 5.2.12 Easier XML Serialization

Serialization is the process of writing the contents, the field and property values, of an object to a location so that those values can be passed on to another application or so that those values can be subsequently used to reconstruct the original object. In .NET, serialization requires the use of three objects: the object being serialized, a Stream object, and a Serializer object. It also requires a surprisingly small amount of code.

All usable Stream objects, such as FileStream and NetworkStream, derive from the abstract base class of Stream. Thus, the same process is used to pass objects between a .NET Web service and a .NET client application as is used to save an application settings object to a file. Under the covers, both activities are making the same Stream method calls to pass bytes into a stream of the appropriate class.

The serializer object, like the stream object, is provided by the .NET Framework. This object, which does both serializing and deserializing, needs a reference to the object being serialized and a reference to the stream object. Four lines of code are required to serialize or deserialize an object, as illustrated by the following code, extracted from the LINQ chapter application, that serializes an application defined object to a file. The object being serialized, the otx object, is a relatively complex object; consisting of related collections of objects: customers, employees, and orders.

```
XmlSerializer xs =
    new XmlSerializer(typeof(AppToXml));
xs.Serialize(fs, otx);
fs.Close();
```

The nice thing about serialization is that the object being serialized does not need to serialize itself. That is, it does not need to provide any custom code to do the serializing. It is the serializer's responsibility to find the fields and properties of the object being serialized and copy them to or from the stream. Thus, the code that does the serialization does not need to be modified as the design of the object being serialized changes.