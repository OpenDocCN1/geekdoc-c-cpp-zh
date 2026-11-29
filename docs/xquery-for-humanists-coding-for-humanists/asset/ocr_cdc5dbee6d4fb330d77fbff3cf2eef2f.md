prevented without much effort if we take the time always to document the values of our incoming and outgoing types.

A second type of documentation uses *comments*. We recall from chapter four that XQuery uses "smiley faces" to delimit comments from surrounding code (`: Hello! :`). You can place comments anywhere in your XQuery code to document how or why your functions do what they do. For instance, we might comment on the example above to make clear why we require that `$resources` be an `xs:integer`.

```
(: This function returns a URL (as a string) to a
resource:
: resources are always made available as integers in the
form:
: http://forhumanists.org/1, etc. :)
declare function local:generate-uri($resource as
xs:integer?)
as xs:string
{
"http://forhumanists.org/" || xs:string($resource)
};
```

This comment explains in narrative fashion why the function requires integers as input values. Comments can help clarify hard-to-intuit portions of your code. There's no need to provide comments on things that your code makes obvious, since well-written code speaks for itself. Comments should supplement and illuminate, both for you and for others.

As useful as they are, free-form comments can only go so far. Imagine if there were a way to generate a cheat sheet about the functions you write so that you and other users of your code could quickly look up information about a function and read your descriptions of them. XQDoc, a community standard for documenting XQuery functions and modules, does just this. By marking up your XQuery modules with XQDoc's special kinds of comments, you can make your code easier to read. Using XQDoc-compatible tools, you can even generate a report about your code in HTML (or other formats like Markdown) directly from your XQDoc comments.