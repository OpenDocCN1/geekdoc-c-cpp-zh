```
Title = rssFeed.Element("title").Value,
            Description = rssFeed.Element("description").Value,
            Link = rssFeed.Element("link").Value,
        };

foreach (var item in query)
{
    Console.WriteLine("TITLE : " + item.Title);
    Console.WriteLine("DESCRIPTION : " + item.description);
    Console.WriteLine("LINK : " + item.link);
}

Console.WriteLine();

var queryPosts = from myPosts in xdoc.Descendants("item")
                select new
                {
                    Title = myPosts.Element("title").Value,
                    Published = DateTime.Parse(
                        myPosts.Element("pubDate").Value),
                    myPosts.Element("pubDate").Value,
                    Description = myPosts.Element("description").Value,
                    Url = myPosts.Element("link").Value,
                    Comments = myPosts.Element("comments").Value
                };

foreach (var item in queryPosts)
{
    Console.WriteLine(item.Title);
}
Console.ReadLine();
}
}
}
```

Here, you can see that the Load method of the XDocument object points to a URL where the XML is retrieved. The first query pulls out all the main sub-elements of the <channel> element in the feed and creates new objects called Title, Description, and Link to get the values of these sub-elements. From here, a foreach statement is run to iterate through all the items found in the query.

The results are as follows:

```
TITLE: Bill Evjen's Blog
DESCRIPTION: Code, Life and Community
LINK: http://geekswithblogs.net/evjen/Default.aspx
```

The second query works through all the <item> elements and the various sub-elements it finds (these are all the blog entries found in the blog). Although a lot of the items found are rolled up into properties, in the foreach loop, only the title property is used. You will see something similar to the following results from this query:

```
AJAX Control Toolkit Controls Grayed Out-HOW TO FIX
Welcome to ASP.NET 4.5!
HTML <input>
IIS 7.0 Rocks the House!
Word Issue-Couldn't Select Text
Microsoft Releases XML Schema Designer CTP1
Silverlight Book
```