If you evaluate this expression, you'll see an empty element is created with an XML Namespace (xmlns) attribute associating the element with the TEI namespace.

```
<placeName xmlns="http://www.tei-c.org/ns/1.0"/>
```

Similarly, with this default element namespace in place, a query for //placeName will return all TEI <placeName> elements, assuming a document that contained them.

While default element namespaces might seem extremely convenient, they have some limitations. One is that the setting does not extend to the namespace of attributes, and some vocabularies (though not TEI) make heavy use of namespaced attributes. Also, with a default element namespace, it becomes much harder to construct or query nodes without a namespace, or, more properly, with an empty namespace URI. For these reasons, we generally avoid declaring a default namespace and instead prefer to declare all namespaces in use with prefixes. By declaring and labeling every element and attribute with a prefix, you might end up typing a bit more, but you'll save yourself from mixing things up later on.

How would you write the query above without declaring a default namespace? Here are two simple ways. First, just declare a namespace and then use its prefix when constructing the element:

```
xquery version "3.1";

declare namespace tei = "http://www.tei-c.org/ns/1.0";

<tei:placeName/>
```

The result of this query looks very similar to the result above, except that the element's qualified name includes the TEI prefix that we bound to the TEI namespace:

```
<tei:placeName xmlns:tei="http://www.tei-c.org/ns/1.0"/>
```

While the results of these two queries might appear different—

```
<placeName xmlns="..."/> vs. <tei:placeName xmlns:tei="..."/>—
```