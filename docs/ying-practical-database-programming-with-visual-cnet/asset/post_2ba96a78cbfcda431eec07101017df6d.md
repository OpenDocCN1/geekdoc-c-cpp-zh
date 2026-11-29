
```
A faculty.Element("phone").Remove();
B faculty.Elements("phone").Remove();
C faculties.Element("faculty").Element("office").RemoveNodes();
D faculty.SetElement("phone", null);
```

Figure 4.58 Some sample code using LINQ to XML to delete XML.

The method SetElement() is designed to work on simple content. With the SetElement(), you can operate on the parent. For example, we could have performed the same update we demonstrated above on the first phone number by using the code that is shown in section B in Figure 4.57.

The results would be identical. If there had been no phone numbers, an XElement named "phone" would have been added under faculty. For example, you might want to add an office to the faculty. If an office is already there, you can update it. If it does not exist, you can insert it. This situation is shown in section C in Figure 4.57.

Also, if you use SetElement() with a value of null, the selected XElement will be deleted. You can remove the office element completely by using the code shown in section D in Figure 4.57. Attributes have a symmetric method called SetAttribute(), which has the similar functionality as SetElement().

### 4.8.2.4 Delete XML

To delete XML elements, navigate to the content you want to delete and call the Remove() method. For example, if you want to delete the first phone number for a faculty, enter the code shown in section A in Figure 4.58.

The Remove() method also works on an IEnumerable, so you could delete all of the phone numbers for a faculty in one call as shown in section B in Figure 4.58.

You can also remove all of the content from an XElement by using the RemoveNodes() method. For example you could remove the content of the first faculty's first office with the statement as shown in section C in Figure 4.58.

Another way to remove an element is to set it to null using the SetElement() method, which we talked about in the last section, Update XML. An example code is shown in section D in Figure 4.58.

## 4.8.3 Manipulate XML Attributes

There is substantial symmetry between working with XElement and XAttribute classes. However, in the LINQ to XML class hierarchy, XElement and XAttribute are quite distinct and do not derive from a common base class. This is because XML attributes are not nodes in the XML tree; they are unordered name/value pairs associated with an XML element. LINQ to XML makes this distinction, but in practice, working with XAttribute is quite similar to working with XElement. Considering the nature of an XML attribute, where they diverge is understandable.

```
<faculties>
<faculty>
<faculty_name>Patrick Tones</faculty_name>
<phone type="home">750-555-0144</phone>
<phone type="work">750-555-0145</phone>
</faculty>
</faculties>
```

Figure 4.59 Sample XML attributes.

```
XElement faculty = new XElement("faculty",
    new XElement("faculty_name", "Patrick Tones"),
    new XElement("phone",
        new XAttribute("type", "home"),
        "750-555-0144"),
    new XElement("phone",
        new XAttribute("type", "work"),
        "750-555-0145"));
```

Figure 4.60 Sample code to create an XAttribute.

### 4.8.3.1 Add XML Attributes

Adding an XAttribute is very similar to adding a simple XElement. In the sample XML shown in Figure 4.59, notice that each phone number has a type attribute that states whether this is a home, work, or mobile phone number.

You create an XAttribute by using functional construction the same way you would create an XElement with a simple type. To create a faculty using functional construction, enter the codes shown in Figure 4.60.

Just as you use the SetElement() method to update, add, or delete elements with simple types, you can do the same using the SetAttribute(XName, object) method on XElement. If the attribute exists, it will be updated. If the attribute does not exist, it will be added. If the value of the object is null, the attribute will be deleted.

### 4.8.3.2 Get XML Attributes

The primary method for accessing an XAttribute is by using the Attribute(XName) method on XElement. For example, to use the type attribute to obtain the contact's home phone number, one can use the piece of code shown in section A in Figure 4.61.

Notice how the Attribute(XName) works similarly to the Element(XName) method. Also, notice that there are identical explicit cast operators, which lets you cast an XAttribute to a variety of simple types.

### 4.8.3.3 Delete XML Attributes

If you want to delete an attribute you can use the Remove() or SetAttribute(XName, object) method passing null as the value of object. For example, to delete the type attribute from the first phone using the Remove() method, use the code shown in section B in Figure 4.61.

```
foreach (p in Faculty.Elements("phone"))
{
    if ((string)p.Attribute("type") == "home")
        Console.Write("Home phone is: " + (string)p);
}
faculty.Elements("phone").First().Attribute("type").Remove();
faculty.Elements("phone").First().SetAttribute("type", null);
```

Figure 4.61 Sample code to get and delete an XAttribute.

Alternatively you can use the SetAttribute() method with a null argument to perform this deleting operation. An example code is shown in section C in Figure 4.61. We have provided a very detailed discussion about the basic components in manipulating XML elements and attributes, now let's go a little deeper on the query XML with LINQ to XML.

## 4.8.4 Query XML with LINQ to XML

The major differentiator for LINQ to XML and other in-memory XML programming APIs is Language-Integrated Query. LINQ provides a consistent query experience across different data models as well as the ability to mix and match data models within a single query. This section describes how to use LINQ with XML. The following section contains a few examples of using LINQ across data models.

Standard query operators form a complete query language for IEnumerable<T>. Standard query operators show up as extension methods on any object that implements IEnumerable<T> and can be invoked like any other method. This approach, calling query methods directly, can be referred to as explicit dot notation. In addition to standard query operators where there are query expressions for the five common query operators:

- Where
- Select
- SelectMany
- OrderBy
- GroupBy

Query expressions provide an ease-of-use layer on top of the underlying explicit dot notation similar to the way that foreach is an ease-of-use mechanism that consists of a call to GetEnumerator() and a while loop. When working with XML, you will probably find both approaches useful. An orientation of the explicit dot notation will give you the underlying principles behind XML Language-Integrated Query, and help you to understand how query expressions simplify things.

The LINQ to XML integration with Language-Integrated Query is apparent in three ways.

1. Leveraging standard query operators
2. Using XML query extensions
3. Using XML transformation

```
<faculties>
    <!-- contact -->
    <faculty_name>Patrick Tones</faculty_name>
    <phone type="home">750-555-0144</phone>
    <phone type="work">750-555-0145</phone>
    <office>MTC-319</office>
    <title>Associate Professor</title>
    <email>patrick@college.edu/email</email>
    <!-- contact -->
    <faculty_name>Greg River</faculty_name>
    <office>MTC-330</office>
    <title>Assistant Professor</title>
    <email>greg@college.edu/email</email>
    <!-- contact -->
    <faculty_name>Scott Money</faculty_name>
    <phone type="home">750-555-0134</phone>
    <phone type="mobile">750-555-0177</phone>
    <office>MTC-335</office>
    <title>Professor</title>
    <email>smony@college.edu/email</email>
</faculties>
```

Figure 4.62 Sample code to create an XElement.

The first is common with any other LINQ-enabled data access technology and contributes to a consistent query experience. The last two provide XML-specific query and transform features.

### 4.8.4.1 Standard Query Operators and XML

LINQ to XML fully leverages standard query operators in a consistent manner, exposing collections that implement the IEnumerable interface. We have provided a very detailed discussion about the Standard Query Operators in Sections 4.1.2, 4.1.3, and 4.1.4. Review those sections for details on how to use standard query operators. In this section we will cover two scenarios that occasionally arise when using standard query operators.

First let's create a XElement with multiple elements that can be queried by using a single Select Standard Query Operator. Enter the code shown in Figure 4.62 to create this sample XElement.

In this XElement, the faculty information is directly created under the root <faculties> element rather than under each separate <faculty> elements. In this way, we flatten out our faculty list and make it simple to be queried.

To use the Standard Query Operator Select to perform the LINQ to XML query, you can use a piece of sample code shown in Figure 4.63. Notice that we used an array initializer to create the sequence of children that will be placed directly under the faculties element.

### 4.8.4.2 XML Query Extensions

XML-specific query extensions provide you with the query operations you would expect when working in an XML tree data structure. These XML-specific query extensions are
