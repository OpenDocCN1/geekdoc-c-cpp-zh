```
new XElement("faculties",
from c in faculties.Elements("faculty")
select new object[]
{
new XComment("faculty"),
new XElement("faculty_name", (string)c.Element("faculty_name")),
new XElement("phone"),
new XElement("office", c.Element("office"))
});
```

Figure 4.63 Sample code to perform the query to an XElement.

analogous to the XPath axes. For example, the Elements() method is equivalent to the XPath * (star) operator. The following sections describe each of the XML-specific query extensions in turn.

The Elements query operator returns the child elements for each XElement in a sequence of XElements (IEnumerable<XElement>). For example, to get the child elements for every faculty in the faculty list, you could do the following:

```
foreach (XElement fi in faculties.Elements("faculty").Elements()
{
 Console.WriteLine(fi);
}
```

Note that the two Elements() methods used in this example are different, although they do identical things. The first Elements is calling the XElement method Elements(), which returns an IEnumerable<XObject>, containing the child elements in the single XElement faculties. The second Elements() method is defined as an extension method on IEnumerable<XObject>. It returns a sequence containing the child elements of every XElement in the list.

If you want all of the children with a particular name, you can use the Elements(XName) overload. A piece of sample codes is shown below:

```
foreach (XElement pi in faculties.Elements("faculty").Elements("phone")
{
 Console.WriteLine(pi);
}
```

This would return all phone numbers related to all children.

# 4.8.4.3 Using Query Expressions with XML

There is nothing unique in the way that LINQ to XML works with query expressions so we will not repeat information here. The following shows a few simple examples of using query expressions with LINQ to XML.

The query shown in section A in Figure 4.64 retrieves all of the offices from the faculties, orders them by faculty name, and then returns them as string (the result of this query is IEnumerable<string>).

The query shown in section B in Figure 4.64 retrieves all faculty members from faculty that have the faculty_id that starts from B and have an area code of 750 ordered by the faculty_name. The result of this query is IEnumerable<XElement>.