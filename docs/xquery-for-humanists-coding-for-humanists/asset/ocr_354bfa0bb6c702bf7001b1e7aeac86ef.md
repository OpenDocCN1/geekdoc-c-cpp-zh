```
/descendant-or-self::identifier[attribute:type = "ISBN-
13"]/
child::text ()
```

This descendant-or-self axis is very helpful if you don't know the structure of the document, but it can also lead to unexpected results if there is more than one `<identifier>` that satisfies the filter in the document.

You can also move back up the tree if you need to. For instance, let's say you are looking for the titles of works published by Yale University Press. You might write a quick XPath to locate XML documents containing a `<press>` element with a child text node whose value is "Yale University Press."

```
/descendant-or-self::press[child::text() = "Yale
University Press"]
```

But how find the title? We need to step back up the tree. Fortunately, there are axis steps available for the purpose. Let's introduce the parent and preceding-sibling axes:

```
/descendant-or-self::press[child::text() = "Yale
University Press"]/
parent::publisher/preceding-sibling::title/text()
```

After locating the correct press, we step back to the `<publisher>` element, locate its sibling `<title>` element, and then return for the value of its text node. It's a bit roundabout, and in practice there might be better ways of discovering this information. But the example exhibits the power of XPath to walk around the nodes of your XML tree.

Figure 4.1 illustrates the core XPath axes. It shows how, starting from the context of the node at the center of the diagram (the solid circle surrounded by a dotted line labeled "self"), the child axis takes us (via the arrows) to the node's five child nodes (surrounded by a dotted line labeled "child"). In the diagram, the dotted lines carefully encompass just those