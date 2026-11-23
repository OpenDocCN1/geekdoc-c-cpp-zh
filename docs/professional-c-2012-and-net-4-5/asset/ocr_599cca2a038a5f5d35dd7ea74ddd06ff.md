# Using XsltArgumentList

XsltArgumentList provides a way to bind an object with methods to a namespace. Once this is done, you can invoke the methods during the transform. Here is an example:

```
private void button3_Click(object sender, EventArgs e)
{
    // new XPathDocument
    XPathDocument doc = new XPathDocument("books.xml");
    // new XslTransform
    XslCompiledTransform trans = new XslCompiledTransform();
    trans.Load("booksarg.xsl");
    // new XsltArgumentList since we are creating a new xml document
    XsltArgumentList argList = new XsltArgumentList("argSample.xml", null);
    // create the XsltArgumentList and new BookUtils object
    XsltArgumentList argBook = new XsltArgumentList();
    BookUtils bu = new BookUtils();
    // add the argumentList about BookUtils
    argBook.AddExtensionObject("urn:XsltSample", bu);
    // new XPathNavigator
    XPathNavigator nav = doc.CreateNavigator();
    // do the transform
    trans.Transform(nav, argBook, xwl);
    xwl.Close();
    webBrowser1.Navigate(AppDomain.CurrentDomain.BaseDirectory + "argSample.xml");
}
```

The following is the code for the BooksUtils class, which is the class that will be called from the transform (code file BookUtils.cs):

```
class BookUtils
{
    public BookUtils() { }

    public string ShowText()
    {
        return "This came from the ShowText method!";
    }
}
```

Here is the output of the transform, formatted for easier viewing (code file argSample.xml):

```
<books>
<discbook>
<booktitle>The Autobiography of Benjamin Franklin</booktitle>
<showtext>This came from the ShowText method!</showtext>
</discbook>
<discbook>
<booktitle>The Confidence Man</booktitle>
<showtext>This came from the ShowText method!</showtext>
</discbook>
<discbook>
<booktitle>The Gorgias</booktitle>
<showtext>This came from the ShowText method!</showtext>
</discbook>
<discbook>
<booktitle>The Great Cookie Caper</booktitle>
<showtext>This came from the ShowText method!</showtext>
</discbook>
</books>
```