The ideal candidate for a weak reference will be easy to calculate and will take up a substantial amount of memory. Naturally, defining “easy to calculate” and “substantial amount of memory” is very application/hardware specific, so let’s rather say that the ideal candidate is something you only want to have one copy of in your application, but you don’t want to explicitly manage its life cycle. To make sure you have some data to work with, whenever you use weak references, you should also add instrumentation/logic to ensure that your weak reference strategy is working. At a minimum, track how often you need to recreate the data and how much time you are spending recreating it.

We can initialize a weak reference with code similar to that in Listing 6.5.

```
```
private WeakReference __weak;
public void Initialize(string xmlPath)
{
    XmlDocument document = new XmlDocument();
    document.Load(xmlPath);
    __weak = new WeakReference(document);
}
```
```

Listing 6.5: Initializing a weak reference.

After the Initialize method, there are no strong references to the XML document that we loaded; the only reference is the weak reference in the __weak variable. If, after we call the Initialize method, the GC runs, then the weak reference will be collected and we will have no access to the document. If the GC does not run, then the original document will still be accessible in the WeakReference variable.

We can interrogate and use the weak reference with code similar to that shown in Listing 6.6.