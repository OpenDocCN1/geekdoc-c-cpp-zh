
```csharp
static void Main()
{
    XDocument xdoc =
        XDocument.Load("http://geekswithblogs.net/evjen/Rss.aspx");

    var query = from rssFeed in xdoc.Descendants("channel")
                select new
                {
                    Title = rssFeed.Element("title").Value,
                    Description = rssFeed.Element("description").Value,
                    Link = rssFeed.Element("link").Value,
                };

    foreach (var item in query)
    {
        Console.WriteLine("TITLE: " + item.Title);
        Console.WriteLine("DESCRIPTION: " + item.Description);
        Console.WriteLine("LINK: " + item.Link);
    }

    Console.WriteLine();

    var queryPosts = from myPosts in xdoc.Descendants("item")
                     select new
                     {
                         Title = myPosts.Element("title").Value,
                         Published =
                             DateTime.Parse(
                                 myPosts.Element("pubDate").Value),
                         Description =
                             myPosts.Element("description").Value,
                         URL = myPosts.Element("link").Value,
                         Comments = myPosts.Element("comments").Value
                     };

    foreach (var item in queryPosts)
    {
        Console.WriteLine(item.Title);
    }
    Console.ReadLine();
}
}
```

Looking at this code, you can see that the Load() method of the XDocument object points to a URL where the XML is retrieved. The first query pulls out all the main subelements of the <channel> element in the feed and creates new objects called Title, Description, and Link to get at the values of these subelements.

From there, a foreach statement is run to iterate through all the items found in this query. The results are as follows:

TITLE: Bill Evjen's Blog
DESCRIPTION: Code, Life and Community
LINK: http://geekswithblogs.net/evjen/Default.aspx

The second query works through all the <item> elements and the various subelements it finds (these are all the blog entries found in the blog). Though a lot of the items found are rolled up into properties, in the foreach loop, only the Title property is used. You will see something similar to the following results from this query:

AJAX Control Toolkit Controls Grayed Out-HOW TO FIX
Welcome .NET 4.0!
Virtual Studio
IIS 7.0 Rocks the House!
Windows Couldn't Select Text
Microsoft Releases XML Schema Designer CTP1
Silverlight Book
Microsoft Taffy as a Beta
Remote Debugging Visual Studio
Windows Vista Updates for Performance and Reliability Issues
First Review of Professional XML
Go to MIX07 for free!
Microsoft Surface and the Future of Home Computing?
Alas my friends-I'm "not" TechEd bound

## MORE QUERY TECHNIQUES FOR XML DOCUMENTS

If you have been working with the XML document hamlet.xml, you will notice that it is quite large. So far, you've seen a couple of ways to query into the XML document in this chapter, but this next section takes a look at reading and writing to the XML document.

## Reading from an XML Document

Earlier you saw just how easy it was to query into an XML document using the LINQ query statements, as shown here:

```csharp
var query = from people in xdoc.Descendants("PERSONA")
select people.Value;
```

This query returned all the players that were found in the document. Using the Element() method of the XDocument object, you can also get at specific values of the XML document that you are working with. For instance, the following XML fragment shows you how the title is represented in the hamlet.xml document:

```xml
<?xml version="1.0"?>
<PLAY>
<TITLE>The Tragedy of Hamlet, Prince of Denmark</TITLE>
<!-- XML removed for clarity-->
</PLAY>
```

As you can see, the <TITLE> element is a nested element of the <PLAY> element. You can easily get at the title by using the following bit of code in your console application:

```csharp
XDocument xdoc = XDocument.Load(@"C:\hamlet.xml");
Console.WriteLine(xdoc.Element("PLAY").Element("TITLE").Value);
```

This bit of code will write out the title, The Tragedy of Hamlet, Prince of Denmark, to the console screen. In the code, you were able to work down the hierarchy of the XML document by using two Element() method calls—first calling the <PLAY> element and then the <TITLE> element found nested within the <PLAY> element.

Looking more at the hamlet.xml document, you will see a large list of players that are defined with the use of the <PERSONA> element:

```xml
<?xml version="1.0"?>
<PLAY>
<TITLE>The Tragedy of Hamlet, Prince of Denmark</TITLE>

<!-- XML removed for clarity-->

<PERSONAE>
  <TITLE>Dramatis Personae</TITLE>
  <PERSONA>CLAUDIUS, king of Denmark. </PERSONA>
  <PERSONA>HAMLET, son to the late king,
  and nephew to the present king.</PERSONA>
  <PERSONA>POLONIUS, lord chamberlain.</PERSONA>
  <PERSONA>HORATIO, friend to Hamlet.</PERSONA>
  <PERSONA>LAERTES, son to Polonius.</PERSONA>
  <PERSONA>LUCIANUS, nephew to the king.</PERSONA>
  <!-- XML removed for clarity-->

</PERSONAE>
```

Now look at this C# query:

```csharp
XDocument xdoc = XDocument.Load(@"C:\hamlet.xml");

Console.WriteLine(
    xdoc.Element("PLAY").Element("PERSONAE").Element("PERSONA").Value);
```

This bit of code starts at <PLAY>, works down to the <PERSONAE> element, and then makes use of the <PERSONA> element. However, using this will produce the following results:

CLAUDIUS, king of Denmark

The reason for this is that although there is a collection of <PERSONA> elements, you are dealing only with the first one that is encountered using the Element().Value call.

## Writing to an XML Document

In addition to reading from an XML document, you can write to the document just as easily. For instance, if you wanted to change the name of the first player of the Hamlet play file, you could use the following code:

```csharp
using System;
using System.Linq;
using System.Xml.Linq;

namespace ConsoleApplication1
{
    class Class1
    {
        static void Main()
        {
            XDocument xdoc = XDocument.Load(@"C:\hamlet.xml");

            xdoc.Element("PLAY").Element("PERSONAE").
                Element("PERSONA").SetValue("Bill Evjen, king of Denmark");

            Console.WriteLine(xdoc.Element("PLAY").
                Element("PERSONAE").Element("PERSONA").Value);

            Console.ReadLine();
        }
    }
}
```

In this case, the first instance of the <PERSONA> element is overwritten with the value of Bill Evjen, King of Denmark using the SetValue() method of the Element() object. After the SetValue() is called and the value is applied to the XML document, the value is then retrieved using the same approach as before. When you run this bit of code, you can indeed see that the value of the first <PERSONA> element has been changed.

Another way to change the document (by adding items to it in this example) is to create the elements you want as XElement objects and then add them to the document:

```csharp
using System;
using System.Linq;
using System.Xml.Linq;

namespace ConsoleApplication1
{
    class Class1
    {
        static void Main()
        {
            XDocument xdoc = XDocument.Load(@"C:\hamlet.xml");

            XElement xe = new XElement("PERSONA",
                "Bill Evjen, King of Denmark");
            xdoc.Element("PLAY").Element("PERSONAE").Add(xe);

            var query = from people in xdoc.Descendants("PERSONA")
                        select people.Value;

            Console.WriteLine("{0} players found", query.Count());

            foreach (var item in query)
            {
                Console.WriteLine(item);
            }
            Console.ReadLine();
        }
    }
}
```

code download ConsoleApplication1.sln

In this case, an XElement document is created called xe. The construction of xe will give you the following XML output:

```xml
<PERSONA>Bill Evjen, king of Denmark</PERSONA>
```

Then using the Element().Add() method from the XDocument object, you are able to add the created element:

```csharp
xdoc.Element("PLAY").Element("PERSONAE").Add(xe);
```

Now when you query all the players, you will find that instead of 26 as before, you now have 27 with the new one at the bottom of the list. In addition to Add(), you can also use AddFirst(), which will do what it says — add it to the beginning of the list instead of the end (which is the default).

## SUMMARY

In this chapter, you explored many aspects of the System.Xml namespace of the .NET Framework. You looked at how to read and write XML documents using the very fast XmlReader- and XmlWriter-based classes. You looked at how the DOM is implemented in .NET and how to use the power of DOM. You saw that XML and ADO.NET are indeed very closely related. A DataSet and an XML document are just two
