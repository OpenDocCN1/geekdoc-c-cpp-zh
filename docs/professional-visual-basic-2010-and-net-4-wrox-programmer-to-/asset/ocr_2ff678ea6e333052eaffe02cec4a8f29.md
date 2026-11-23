# DOM Traversing XML

The first DOM example loads an XML document into an XmlDocument object using a string that contains the actual XML document. The example over the next few pages simply traverses each XML element (xmlNode) in the document (xmlDocument) and displays the data to the console. The data associated with this example is contained in a variable, rawData, which is initialized as follows:

```
```vb
Dim rawData =
    <MultiFilmOrders>
        <FilmOrder>
            <name>Grease</name>
            <filmId>101</filmId>
            <quantity>10</quantity>
        </FilmOrder>
        <FilmOrder>
            <name>Lawrence of Arabia</name>
            <filmId>102</filmId>
            <quantity>10</quantity>
        </FilmOrder>
    </MultiFilmOrders>
```
```

Code snippet from DomReading

The XML document in rawData is a portion of the XML hierarchy associated with a movie order. Notice the lack of quotation marks around the XML. This is an XML literal. XML literals allow you to insert a block of XML directly into your VB source code. They can be written over a number of lines, and can be used wherever you might normally load an XML file.

The basic idea in processing this data is to traverse each <FilmOrder> element in order to display the data it contains. Each node corresponding to a <FilmOrder> element can be retrieved for your XmlDocument using the GetElementsByTagName method (specifying a tag name of FilmOrder). The GetElementsByTagName method returns a list of XmlNode objects in the form of a collection of type XmlNodeList. Using the For Each statement to construct this list, the XmlNodeList (movieOrderNodes) can be traversed as individual XmlNode elements (movieOrderNode). The code for handling this is as follows:

```
```vb
Dim xmlDoc As New XmlDocument
Dim movieOrderNodes As XmlNodeList
Dim movieOrderNode As XmlNode
xmlDoc.LoadXml(rawData.ToString())
' Traverse each <FilmOrder>
movieOrderNodes = xmlDoc.GetElementsByTagName("FilmOrder")
For Each movieOrderNode In movieOrderNodes
    ' Process <name>, <filmId> and <quantity> here
    *************************************************
Next
```
```

Code snippet from DomReading

Each XmlNode can then have its contents displayed by traversing the children of this node using the ChildNodes method. This method returns an XmlNodeList (baseDataNodes) that can be traversed one XmlNodeList element at a time:

```
```vb
Dim baseDataNodes As XmlNodeList
Dim bFirstInRow As Boolean
Dim baseDataNode As XmlNode
Dim firstDataRow As Boolean = True
For Each baseDataNode As XmlNode In baseDataNodes
    If (bFirstInRow) Then
        bFirstInRow = False
    Else
        Console.Write(" , ")
```
```