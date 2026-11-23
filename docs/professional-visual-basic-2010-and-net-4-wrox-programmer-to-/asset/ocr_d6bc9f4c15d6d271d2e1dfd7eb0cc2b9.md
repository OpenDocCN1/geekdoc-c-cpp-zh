```
End If
Console.Write(baseDataNode.Name & " : " & baseDataNode.InnerText)
Next
Console.WriteLine()
```

Code snippet from DomReading

The bulk of the preceding code retrieves the name of the node using the Name property and the InnerText property of the node. The InnerText property of each XmlNode retrieved contains the data associated with the XML elements (nodes). names, cfilmId, and <quantity>. The example displays the contents of the XML elements using Console.Write. The XML document is displayed to the console as follows:

```
name: Grease, quantity: 10
name: Lawrence of Arabia, quantity: 10
```

Other, more practical methods of using this data could have been implemented, including the following:

+   - The contents could have been directed to an ASP.NET Response object, and the data retrieved could have been used to create an HTML table (<table> table, <tr> row, and <td> data) that would be written to the Response object.
+   - The data traversed could have been directed to a ListBox or ComboBox Windows Forms control. This would enable the data returned to be selected as part of a GUI application.
+   - The data could have been edited as part of your application's business rules. For example, you could have used the traversal to verify that the <filmId> matched the <name>. Something like this could be done if you wanted to validate the data entered into the XML document in any manner.

# Writing XML with the DOM

You can also use the DOM to create or edit XML documents. Creating new XML items is a two-step process, however. First, you use the containing document to create the new element, attribute, or comment (or other node type), and then you add that at the appropriate location in the document.

Just as there are a number of methods in the DOM for reading the XML, there are also methods for creating new nodes. The XmlDocument class has the basic CreateNode method, as well as specific methods for creating the different node types, such as CreateElement, CreateAttribute, CreateComment, and others. Once the node is created, you add it in place using the AppendChild method of XmlNode (or one of the children of XmlNode).

Create a new project that will be used to demonstrate writing XML with the DOM. Most of the work in this sample will be done in two functions, so the Main method can remain simple:

```
Sub Main()
    Dim data As String
    Dim fileName As String = "filmorama.xml"
    data = GenerateXml(fileName)

    Console.WriteLine(data)
    Console.WriteLine("Press ENTER to continue")
    Console.ReadLine()
End Sub
```

Code snippet from DomWriting

The GenerateXml function creates the initial XmlDocument, and calls the CreateFilmOrder function multiple times to add a number of items to the structure. This creates a hierarchical XML document that can then be used elsewhere in your application. Typically, you would use the Save method to write