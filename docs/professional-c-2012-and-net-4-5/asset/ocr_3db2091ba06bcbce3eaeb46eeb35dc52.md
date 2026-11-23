There is also a ReadXmlSchema method. This reads in a standalone schema and creates the tables, columns, and relations. You use this if your schema is not inline with your data. ReadXmlSchema has the same four overloads: a string with filename and pathname, a Stream-based object, a TextReader-based object, and an XmlReader-based object.

To confirm that the data tables are being created properly, you can iterate through the tables and columns and display the names in the text box, and then compare this to the database to verify that all is well. The last foreach loops perform this task. Figure 34-6 shows the output.

![](bbox=[0.52, 0.08, 0.93, 0.38])

FIGURE 34-6

Looking at the list box, you can confirm that in the data tables that were created, all the columns have the correct names and data types.

Something else you might want to note is that, because the previous two examples did not transfer any data to or from a database, no SqlDataAdapter or SqlConnection was defined. This shows the real flexibility of both the System.Xml namespace and ADO.NET; you can look at the same data in multiple formats. Whether you need to do a transform and show the data in HTML format, or whether you need to bind the data to a grid, you can take the same data and, with just a method call, have it in the required format.

# SERIALIZING OBJECTS IN XML

Serializing is the process of persisting an object to disk. Another part of your application, or even a separate application, can deserialize the object, and it will be in the same state it was in prior to serialization. The .NET Framework includes a couple of ways to do this.

This section looks at the System.Xml.Serialization namespace, which contains classes used to serialize objects into XML documents or streams. This means that an object’s public properties and public fields are converted into XML elements, attributes, or both.

The most important class in the System.Xml.Serialization namespace is XmlSerializer. To serialize an object, you first need to instantiate an XmlSerializer object, specifying the type of the object to serialize. Then you need to instantiate a stream/writer object to write the file to a stream/document. The final step is to call Serialize method on the XmlSerializer, passing it the stream/writer object and the object to serialize.

Data that can be serialized can be primitive types, fields, arrays, and embedded XML in the form of XmlElement and XmlAttribute objects. To deserialize an object from an XML document, you reverse the process in the previous example. You create a stream/reader and an XmlSerializer object and then pass the stream/reader to the Deserialize method. This method returns the deserialized object, although it needs to be cast to the correct type.

> > NOTE The XML serializer cannot convert private data, only public data, and it cannot serialize object graphs. However, these are not serious limitations; by carefully designing your classes, you should be able to easily avoid these issues. If you do need to be able to serialize public and private data as well as an object graph containing many nested objects, use the System.Runtime.Serialization.Formatters.Binary namespace.