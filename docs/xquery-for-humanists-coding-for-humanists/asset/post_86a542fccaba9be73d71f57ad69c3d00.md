
sure that documents contain the expected information before saving them. You'd also need to generate names for the documents and specify the name of the database. If you perform these checks using functions, then be aware that by default, all of these functions would be available to users of your modules. (This is only a practical concern if another programmer uses your system or if you share your code with others.) So a user might, perhaps naively or unknowingly, call a function that saves the document without calling the functions that verify the document's compliance to your expectations. Bad things could ensue, or at least become latent problems in your data.

How do you get around this problem? XQuery provides a facility called function annotations to handle this scenario. Function annotations allow you to indicate which functions should be public, that is, accessible from other modules, and which should be private, or accessible only within the module itself. The syntax for adding function annotations is straightforward. You add either %public or %private after the keyword declare.

We could add function annotations to distinguish between private and public functions in the TEI module we have been building.

```
xquery version "3.1";

module namespace tf = "http://xquery.forhumanists.org/
tei-functions";

import module namespace functx = "http://www.functx.com"
at "http://www.xqueryfunctions.com/xq/functx-1.0-
doc-2007-01.xq";

declare namespace tei = "http://www.tei-c.org/ns/1.0";

declare %public function tf:make-tei-title($title as
xs:string, $subtitle as xs:string?)
as element(tei:title)
{
    <title type="full" xmlns="http://www.tei-c.org/ns/1.0">
    <title type="main">{ tf:capitalize($title) }
    </title>
    <title type="subtitle">{ tf:capitalize($subtitle) }
    </title>
</title>
};
```

```
declare %private function tf:capitalize($title as xs:string?) as xs:string? {
    let $title := fn:lower-case($title)
    let $words := fn:tokenize($title, " ")
    let $words :=
    for $word in $words
    let $word := functx:capitalize-first($word)
    return $word
    return fn:string-join($words, " ")
};
```

The second function imposes a uniform capitalization on words in a title. It takes a string (or the empty sequence) as its argument and returns a string (or the empty sequence). The first `let` clause binds the outcome of the `fn:lower-case()` function, which converts the string to all lowercase, just so that we start with a consistent case. In the second clause, we tokenize the string. That is, we split apart the string into a sequence of words. The `fn:tokenize()` function requires two arguments. The first is the string we want to split into words and the second is the delimiter to split the words by. In this case, we're splitting the words based on the usage of a single space character between the words. We then iterate through the sequence of words, capitalizing all the first letters of words in our sequence. (To make this function really usable, we'd also have to account for stop words like "a", "the", "at", and so forth that shouldn't be capitalized unless they're at the beginning of the title.) Finally, we join the sequence of words back together again, connecting them by once again using white space as a delimiter.

Also, we have annotated our `capitalize()` function as `%private`, making it usable by our `make-tei-title()` function but not from outside the library. If you try to call this function from anywhere other than a function in the same library, you’ll receive an error. The function has been rendered invisible to the external world. Since functions are visible by default, the `%public` annotation simply affirms what’s already the case. Still, it might be useful to annotate functions as `%public` to make it easy to see which functions a library exposes and which it keeps private.

## 6.3.4 Wrapping up

Organizing functions into function libraries constitutes a significant part of the art of building XQuery programs. We say “art” because there is no single best way to distribute your functions into libraries. Obviously, everything depends on what you are seeking to accomplish with your program. There are, however, patterns that have emerged from practice.9 It’s always a good idea to give thought to the architecture of your application before you start coding. By sorting your functions into libraries and annotating functions within them as public or private, the code you produce will be much easier to use and maintain over the long term.

We covered a lot ground in this chapter! We started with advice about how to explore the built-in library module. We showed you how to extend functions in that library by writing your own functions. We turned next to XQuery files (or modules), distinguishing between main modules and library modules. We demonstrated how to import function libraries into another XQuery file. Finally, we illustrated how to build your own function libraries and to annotate the functions as public or private. At this point, you’ve learned enough of the basics to begin writing and sharing serious XQuery programs. We still haven’t covered a lot of the syntax, however. We’ll cover additional XQuery operators in the coming chapter. We’ll also learn how to handle non-XML data.

## 6.4 Questions and Exercises

Use the following questions to review your grasp of the material, or for discussion with your classmates:

- 1. What do we mean by XQuery's built-in function library?
- 2. What is the prefix for the default function namespace?
- 3. Where can you go to look up the functions in XQuery's built-in function library?
- 4. What is an example of a function with more than one signature? Why might a function have multiple signatures?
- 5. What is a sequence, and how do you construct one?
- 6. What do the fn:head() and fn:tail() functions do?
- 7. What is an extension function? What is a user-defined function?
- 8. What are some of the areas where the EXPath community has extended XQuery?
- 9. What is an inline function?
- 10. Imagine you are creating a bibliography or biographical database. What kinds of user-defined functions might you want to include in your function library for displaying the names in the database?
- 11. Why might you want to annotate some of your functions as “private” versus “public”?

Try these exercises to expand your grasp of the material:

- 1. Let’s get familiar with some of the websites that provide full descriptions for XQuery’s built-in functions. Go to the XQuery Functions website, www.xqueryfunctions.com, and notice how the functions are grouped by area: strings, numbers, dates and times, sequences, nodes, and so on. Select an area that looks interesting to you, and notice that some functions have the fn: prefix whereas some have the functx prefix; the former are the built-in functions, and the latter are part of the FnCtx function library. Choose a built-in function such as fn:substring() (under Strings > Substrings), and look at how the function signature is written. Compare this to the same function’s listing in the XPath and XQuery Functions and Operators specification, www.w3.org/TR/xpath-functions-31. (Search within the page for the function.) What are some of the differences in the presentation?

- 2. Read the “Function Documentation” article on our companion website to explore your XQuery implementation’s built-in tools for browsing function documentation and looking up functions as you type.

- 3. Use the one- and two-argument forms of `fn:substring()` to retrieve the word "Humanities" from the phrase "Digital Humanities".

- 4. Given a sequence of the names of prominent Japanese figures who ruled colonial Taiwan ("Shinpei Gotō", "Gentarō Kodama", and "Kenjirō Den"), what do `fn:head()` and `fn:tail()` return?

- 5. Write a user-defined function, `local:construct-english-list()`, that takes a sequence of phrases, such as the names above, and returns them in the form of a list in English (comma-delimited, with the word "and" preceding the final item): "Shinpei Gotō, Gentarō Kodama, and Kenjirō Den". Can you make the names appear in alphabetical order?

- 6. Re-write this "English list" function above as an anonymous function.

- 7. Write a user-defined function, `local:construct-teipersName()`, that takes a given name and a family name as its two arguments and constructs a TEI `<persName>` element in the following form:

```xml
<persName xmlns="http://www.tei-c.org/ns/1.0">
  <forename>Shinpei</forename>
  <surname>Gotō</surname>
</persName>
```

(Hint: The Japanese names listed above are all formatted with the given name followed by the family name for our purposes, though the family name would normally come first.)

- 8. Write a user-defined function, `local:transform-persName()`, that takes a `<persName>` element like this and returns the name in the form, "GOTŌ Shinpei" (with the family name in all capital letters).

- 9. Write a user-defined function, `local:transform-persNames-into-english-list()`, that takes a sequence of TEI `<persName>` elements like the one above, and returns the names in the form, "GOTŌ Shinpei, KODAMA Gentarō, and DEN Kenjirō". Can you sort results by surname?

- 10. Create a library module to house your functions for creating TEI `<persName>` elements and displaying names as alphabetized
