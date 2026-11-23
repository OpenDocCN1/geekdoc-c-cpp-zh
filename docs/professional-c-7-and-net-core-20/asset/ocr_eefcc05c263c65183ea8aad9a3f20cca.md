To display the documents with the DocumentManager<T> class, you can cast the type T to the interface IDocument to display the title:

```
public void DisplayAllDocuments()
{
    foreach (T doc in documentQueue)
    {
        Console.WriteLine(((IDocument)doc).Title);
    }
}
```

The problem here is that doing a cast results in a runtime exception if the type T does not implement the interface TDocument. Instead, it would be better to define a constraint with the DocumentManager<T>Document> class specifying that the type TDocument must implement the interface IDocument. To clarify the requirement in the name of the generic type, T is changed to TDocument. The where clause defines the requirement to implement the interface IDocument (code file DocumentManager/DocumentManager.cs):

```
public class DocumentManager<TDocument>
    where TDocument : IDocument
{
}
```

> NOTE When adding a constraint to a generic type, it’s a good idea to have some information with the generic parameter name. The sample code is now using TDocument instead of T for the generic parameter. For the compiler, the parameter name doesn’t matter, but it is more readable.

This way you can write the foreach statement in such a way that the type TDocument contains the property Title. You get support from Visual Studio IntelliSense and the compiler:

```
public void DisplayAllDocuments()
{
    foreach (TDocument doc in documentQueue)
    {
        Console.WriteLine(doc.Title);
    }
}
```

In the Main method, the DocumentManager<TDocument> class is instantiated with the type Document that implements the required interface IDocument. Then new documents are added and displayed, and one of the documents is retrieved (code file DocumentManager/Program.cs):

```
public static void Main()
{
    var dm = new DocumentManager<Document>();
    dm.AddDocument(new Document { Title = "Sample A" });
    dm.AddDocument(new Document { Title = "Sample B" });
    dm.DisplayAllDocuments();
    if (dm.IsDocumentAvailable)
    {
        Document d = dm.GetDocument();
        Console.WriteLine(d.Content);
    }
}
```

The DocumentManager now works with any class that implements the interface IDocument.

In the sample application, you’ve seen an interface constraint. Generics support several constraint types, indicated in the following table.