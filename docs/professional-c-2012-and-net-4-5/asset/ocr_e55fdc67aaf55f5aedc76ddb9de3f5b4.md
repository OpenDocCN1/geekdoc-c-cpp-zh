A quick comment regarding the SelectSingleNode method: this is an XPath implementation in the XmlDocument class. Both the SelectSingleNode and SelectNodes methods are defined in XmlNode, in which XmlDocument is based on. SelectSingleNode returns an XmlNode, and SelectNodes returns an XmlNodeList. However, the System.Xml.XPath namespace contains a richer XPath implementation, which you will look at later in the chapter.

# Inserting Nodes

Earlier, you looked at an example using XmlTextWriter that created a new document. The limitation was that it would not insert a node into a current document. With the XmlDocument class, you can do just that. Change the button_Click event handler from the last example to the following:

```
```csharp
private void button1_Click(object sender, System.EventArgs e)
{
    // change path to match your structure
    //doc.Load("books.xml");
    // create a new book element
    XmlElement newBook = doc.CreateElement("book");
    // set some attributes
    newBook.SetAttribute("genre", "Mystery");
    newBook.SetAttribute("publicationdate", "2001");
    newBook.SetAttribute("ISBN", "123456789");
    // create the title element
    XmlElement newTitle = doc.CreateElement("title");
    newTitle.InnerText = "Case of the Missing Cookie";
    newBook.AppendChild(newTitle);
    // create the author element
    XmlElement newAuthor = doc.CreateElement("author");
    newBook.AppendChild(newAuthor);
    // create new name element
    XmlElement newName = doc.CreateElement("name");
    newName.InnerText = "Terry Monster";
    newAuthor.AppendChild(newName);
    // create new price element
    XmlElement newPrice = doc.CreateElement("price");
    newPrice.InnerText = "9.95";
    newBook.AppendChild(newPrice);
    // add to the current document
    //doc.DocumentElement.AppendChild(newBook);
    // write out the doc to disk
    XmlTextWriter tr = new XmlTextWriter("booksEdit.xml", null);
    tr.Formatting = Formatting.Indented;
    doc.WriteContentTo(tr);
    tr.Close();
    // load listbox with all of the titles, including new one
    foreach (XmlNode nodeList in doc.GetElementsByTagName("title"))
    textBox1.Text += nodeList.OuterXml + "\r\n";
    }
}
```
```

After executing this code, you end up with the same functionality as in the previous example, but there is one additional book in the text box, The Case of the Missing Cookie (a soon-to-be classic). If you look closely at the code, you can see that this is actually a fairly simple process. The first thing that you do is create a new book element:

```
```csharp
XmlElement newBook = doc.CreateElement("book");
```
```