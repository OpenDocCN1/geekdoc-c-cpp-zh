![](bbox=[0.102, 0.088, 0.688, 0.318])

In this case, you can see that the subnamespace was applied to everything you specified except for the `<Address>`, `<City>`, `<State>`, and `<Country>` elements because they inherit from their parent, `<CompanyAddress>`, which has the namespace declaration.

# XComment

The XComment object enables you to easily add XML comments to your XML documents. The following example shows the addition of a comment to the top of the document:

```
using System;
using System.Linq;
using System.Xml.Linq;

namespace ConsoleApplication1
{
    class Class1
    {
        static void Main(string[] args)
        {
            XDocument xdoc = new XDocument();

            XComment xc = new XComment("Here is a comment.");
            xdoc.Add(xc);

            XElement xe = new XElement("Company",
                new XElement("CompanyName", "Lipper"),
                new XComment("Here is another comment."),
                new XElement("Address", "113 Main Street"),
                new XElement("City", "St. Louis"),
                new XElement("State", "MO"),
                new XElement("Country", "USA"));

            xdoc.Add(xe);

            Console.WriteLine(xdoc.ToString());
            Console.ReadLine();
        }
    }
}
```