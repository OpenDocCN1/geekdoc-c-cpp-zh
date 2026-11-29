XQuery processors, so you'll want to read about its capabilities for the specific processor you're using.

Now that we've seen how to put documents somewhere and to get them back again, we're ready to start changing them. As with any updating expression, you'll receive the empty sequence if things went all right (or, in some cases, even if things went awry). So we'll use fn:doc() after each example to see what actually happened.

> Note: The following examples assume you've already put the book.xml document somewhere your XQuery processor can access it. If you haven't yet, go ahead and store the document before trying out the expressions below.

OK, we're ready now to make some changes. Let's add a new genre to the book. How about “Science Fiction”? We make this change just as we did with updating expressions, except that we do not make a copy of the node first. We just use the insert expression. Remember that we're retrieving the document node with fn:doc() so we need to write a path expression to navigate to the document's root element <book> before we can insert anything into it.

```
xquery version "3.1";

let $book := fn:doc("book.xml")
return
insert node <genre>Science Fiction</genre> into $book/
book
```

The updating expression returns an empty sequence. However, if you use fn:doc() to examine the document, you should find that a <genre> element has been inserted as a child node of the <book> element.

If you didn't get that result, there are a couple of things to check. First, did you make sure to put a document into storage? If you receive an error that your document could not be found, check its availability with the fn:doc() function. If you can load your document with fn:doc() but it doesn't show any change, you're probably dealing with an issue specific to your XQuery processor.5 Consult our companion website