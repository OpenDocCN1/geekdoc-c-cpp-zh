![](bbox=[0.095, 0.085, 0.645, 0.305])

FIGURE 9-11

You can also use inline variables in the XML document. For instance, if you wanted to declare the value of the `<CompanyName>` element outside the XML literal, then you could use a construct similar to the following:

```
Module Module1
    Sub Main()
        Dim companyName As String = "Wrox"
        Dim xe As XElement = _
            <Company>
                <CompanyName><%= companyName %></CompanyName>
                <CompanyAddress>
                    <StreetAddress>
                        <Line1>123 Main Street</Line1>
                        <City>Redmond</City>
                        <State>WA</State>
                        <Country>USA</Country>
                        <Zip>98052-7574</Zip>
                    </StreetAddress>
                </CompanyAddress>
            </Company>
        Console.WriteLine(xe.ToString())
        Console.ReadLine()
    End Sub
End Module
```

In this case, the `<CompanyName>` element is assigned a value of `Wrox` from the `companyName` variable, using the syntax `<%= companyName %>`.

# USING LINQ TO QUERY XML DOCUMENTS

Now that you can get your XML documents into an `XDocument` object and work with the various parts of this document, you can also use LINQ to XML to query your XML documents and work with the results.

# Querying Static XML Documents

Notice that querying a static XML document using LINQ to XML takes almost no work at all. The following example makes use of the `hamlet.xml` file, querying for all the players (actors) who appear in a play. Each of these players is defined in the XML document with the `<PERSONA>` element:

```
Module Main
    Sub Main()
        Dim xdoc As XDocument = XDocument.Load("C:\hamlet.xml")
        Dim query = From people In xdoc.Descendants("PERSONA") _
            Select people.Value
```