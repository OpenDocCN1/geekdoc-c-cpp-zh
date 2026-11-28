a different version of the object type (newer or older), can pose a problem. There are tools available to better handle these scenarios:

+   • The OptionalField attribute can be used to allow deserialization when a field is missing in the data.

+   • Methods to be invoked before or after serialization or deserialization can be annotated with attributes (OnSerializing, OnSerialized, OnDeserializing, and OnDeserialized).

Further details about these are out of the scope of this book. If you are interested, look up the online documentation.

Binary serialization is the basis of .NET remoting – a framework for rich and efficient communication between .NET processes. That’s also the only scenario for which binary serialization is still recommended. With WCF as a more modern replacement for .NET remoting, the use of binary serialization should today be limited to maintenance of legacy code.

Of course, there are many other serialization formats in use today. Since there’s no built-in support in the .NET framework for them, third party libraries will need to be used in these cases, e.g.:

+   • Json.NET for JSON serialization (commonly used in REST services)

+   • Protobuf-net for use with protocol buffers – Google’s highly optimized serialization format.