
```
<!-- Additional subsections -->
</ul>
</li>
<!-- Additional sections -->
</ul>
</li>
<!-- Additional chapters -->
</ul>
```

For this purpose, our recursive typeswitch technique applies, but this time we are interested only in the top-level structural elements, <text>, <div>, and <head>, so our typeswitch expression only has cases for these elements:

```
xquery version "3.1";

declare namespace tei="http://www.tei-c.org/ns/1.0";

declare function local:toc($originals as node()*)
{
    for $original in $originals
    return
        typeswitch ($original)
        case element(tei:text) return
            <nav>
            <h2>Table of Contents</h2>
            <ul>{ local:toc($original/node()) }</ul>
            </nav>
        case element(tei:div) return
            <li>
            <a href="#{$original/@xml:id}">{ local:toc($original/tei:head) }</a>
            {
            if ($original/tei:div) then
                <ul>{
                local:toc($original/tei:div)</ul>
            else (
            )
            </li>
        case element(tei:head) return $original/string()
        case element() return local:toc($original/node())
        default return ()
);
```

Using this function, we can create the table of contents. To do so, we would just bind our TEI <text> element to a variable like $text, then pass the text to our function by calling local:toc($text). This typeswitch expression has five rules:

- 1. Turn any TEI <text> element into an HTML <nav> element. Inside this element, place the title “Table of Contents,” and start the table of contents off with an outer <ul> element. Inside this element, recursively call our local:toc() function again, but this time, pass all child nodes to the function for further processing.

- 2. Turn any TEI <div> element into an HTML <li> element. Inside this element, place a link in the form of an HTML <a> element with an href attribute containing the destination for the link: a # character (a convention for pointing to a target element on the same page), followed by the <div> element’s own xml:id attribute. Clicking on a resulting link like <a href="#ch1"> would take us to the element on the page with a matching id attribute: <section id="ch1">. Inside the <a> element we recursively call the local:toc() function on the <div> element’s child <head> element; see §3 below to find out what happens to the <head> element. Following this link, we add a conditional expression to check for the presence of any child <div> elements; if any are found, we start a new sub-list in our table of contents with an HTML <ul> element. Inside this element, we do as we did with rule #1 above: recursively call our local:toc() function again and pass all child nodes to the function for further processing. If there are no child <div> elements, though, we simply close the <li> element without starting any new sub-lists.

- 3. Take any TEI `<head>` element and return its string value. This is sufficient if your headings are unadorned text, but if they contain any italic text or other features, you will probably want to add special rules for turning, say, a TEI `<emph>` element into an HTML `<em>` element.

- 4. Take any other TEI elements, and pass them recursively through the `local:toc()` function for further processing. Without this, your function might miss some levels of the table of contents, because it would stop at the first `<div>` element that did not have a direct child `<div>` element.

- 5. Take any other nodes not handled by the above rules (such as comment, text, or processing instruction nodes), and drop them from the output.

By building on this pattern, you can define your own transformations for tables of contents, renderings of text in HTML, or even optional renderings that take user input. You might give the user the option to toggle between original and regularized spellings. To do this, you could either create an alternate function, or you could add a second parameter to your function, called `$options`, which the function could examine for options like `map { "show-regularized-spellings": true() }` to drive your derived presentation logic for TEI `<choice>`, `<reg>`, and `<orig>` elements. 12

The examples above have focused on transforming to HTML, but the possible applications are hardly limited to this. In terms of formats, recursive typeswitch has been used to generate ebooks (EPUB), PDFs (via XSL-FO), plain text editions of TEI texts, and even XQuery modules.

Think of recursive typeswitch as a technique for enriching or simplifying data, or creating derivative views to highlight patterns. Of course, recursive typeswitch isn't always the answer; certain transformations can be accomplished using techniques such as simple XPath or FLWOR expressions, recursive FLWOR expressions without typeswitch, and XQuery Update. You might have an XSLT stylesheet that performs the transformations you need, and there is no need to reinvent the wheel by adapting these stylesheets to XQuery. But if you find yourself having to learn or re-learn XSLT just to edit someone else's stylesheet, you might benefit in the long run from keeping core functionality in the language you know best.

## 8.5 Higher-Order Functions

As we close out this chapter on functional programming, let’s revisit the concept of a function again. We’ve seen how functions accept and return different types of information as inputs and outputs. We’ve built functions that accept strings and return booleans. We’ve also built functions that accept strings and return elements. But functions can accept and return many more types than strings, booleans, and elements. Among other things, functions can accept and return functions. A higher-order function is a function that either takes a function as an argument or evaluates to a function.

If the concept of a higher-order function sounds complicated, don’t worry! You’ve already seen higher-order functions in practice. When we used a simple map operator to apply a function to all the items in a sequence, we were essentially writing a higher-order function. A fold represents another instance of a higher-order function. Using higher-order functions allows us to write more modular and re-usable code.

In the following example, we’ll explore a higher-order function called fn:filter(). As the name suggests, the function filters out items in a sequence based on any criteria that you provide. We’ll write a filter to screen out English poets who did not live during certain historical time periods. Here’s the list of our poets:

- Shakespeare (1564–1616)
- Milton (1608–1674)
- Dryden (1631–1700)
- Blake (1757–1827)
- Keats (1795–1821)

How can we write a function that filters out anyone in this list who did not live during the seventeenth century?

Let’s begin by looking at the signature of the fn:filter() function:

```
fn:filter($seq as item()*, $f as function(item()) as xs:boolean as item()*)
```

There's a lot happening in this signature, so we'll unpack it section by section.

- The first argument ($seq) requires a sequence of any number of items. We'll pass in our list of poet's names and dates as this argument.
- The second argument ($f) must be a function. Note that this function has its own signature; it must accept a single item and return either `true` or `false`. We'll need to write a function with that precise signature as our second argument to `fn:filter()`.
- The return value of the function is again a sequence of any number of items. In other words, it will return to us a version of our sequence minus any items that did not pass the boolean test we supplied in our second argument.

The requirement that we pass in a function as the second argument is what makes `fn:filter()` a higher-order function. The filter function itself looks quite simple, really.

```
let $writers :=
(
    "Shakespeare (1564-1616)",
    "Milton (1608-1674)",
    "Dryden (1631-1700)",
    "Blake (1757-1827)",
    "Keats (1795-1821)"
)
return fn:filter($writers, $check-dates(?, local:is-seventeenth#1))
```

The result of this expression will be a filtered sequence with only the seventeenth-century poets: "Shakespeare (1564-1616)", "Milton (1608-1674)", "Dryden (1631-1700)". If you look closely at the second argument, $check-dates, however, you'll notice a couple of unfamiliar operators: ? and #1. We'll explain the meaning of those operators as we walk through the function below.
