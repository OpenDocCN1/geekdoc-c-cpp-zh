
Now, let's dive into the fun stuff, the expressions you can put in the query body!

## 5.2 Enclosed Expressions and Curly Braces

How would we insert the results of our earlier Nashville `fn:concat()` function into our `<placeName>` element? We could try inserting the function right in between the open and close tags of the element, but we would be sorely disappointed. Let's try it and see anyway:

```
xquery version "3.1";

declare namespace tei = "http://www.tei-c.org/ns/1.0";

<placeName xmlns="http://www.tei-c.org/ns/1.0">
fn:concat("Nashville", ", ", " ", "TN")
</placeName>
```

This query still returns a TEI `<placeName>` element, but the content isn't quite what we expected. It includes the parts of the XQuery we had hoped would be interpreted—the part starting with `fn:concat` (all the way to the close parenthesis)! In order to tell the XQuery processor to interpret the `fn:concat()` function, rather than treat it as a literal string, we need to enclose the function in curly braces (`{ }`). With this crucial insight in hand, let's add curly braces around the function:

```
xquery version "3.1";

declare namespace tei = "http://www.tei-c.org/ns/1.0";

<placeName xmlns="http://www.tei-c.org/ns/1.0">
{ fn:concat("Nashville", ", ", " ", "TN") }
</placeName>
```

This returns the expected result:

```
<placeName xmlns="http://www.tei-c.org/ns/1.0">Nashville, TN</placeName>
```

In this query, we alternated between a **direct element constructor**—the syntax for constructing XML elements that use angle brackets (`<` and `>`)—and an **enclosed expression**—an XQuery expression wrapped in curly braces. This use of both syntaxes—alternating between direct constructors and enclosed expressions—is extremely common in XQuery. You will see it used throughout the rest of this book, and before long you might find yourself constructing onion-like XQuery code, interleaving layer upon layer of direct constructors and enclosed expressions. Enclosed expressions aren’t limited to the dynamic generation of an element’s contents. We can use enclosed expressions inside every kind of item in XQuery: attributes, comments, strings, and so on. For example, we can insert an enclosed expression into the middle of a string:

```
xquery version "3.1";

<p>Wicentowski is { fn:string-length("Wicentowski") }
letters long in the Roman alphabet, but only
{ fn:string-length("ウィセントースキー") }
in Japanese kana.</p>
```

Enclosed expressions are used in many ways that we’ll explore in later chapters, but the specifics of how can wait. For now, the important thing is that you learn to spot curly braces. When you see them, know that what’s inside the braces is an expression that is going to be evaluated—it’s not a literal string.

## 5.3 FLWOR Expressions

The FLWOR expression (pronounced “flower”) is among the most powerful and distinctive features of XQuery. The acronym stands for “for, let, where, order by, and return.” These are names of the primary **clauses** in FLWOR expressions. A FLWOR expression is an expression like any other we’ve already seen, such as the path expressions and functions we covered in the last chapter. Like any expression, a FLWOR expression must always return a value, even if that value is the empty sequence. You'll see why the latter is important in the examples below.

### 5.3.1 Binding Variables

So what's a FLWOR expression good for? A basic function of FLWOR expressions is binding values to variables. Let's unpack this phrase. First, what do we mean by value and variable? A value is some piece of information, and a variable represents that value, like a nickname or a placeholder for it. Would you rather type a value over and over each time you want to use it? You might find it more convenient to refer to it by a nickname. Now, what do we mean by binding a variable to a value? Think about how book is bound: once the cover of a book is stitched or glued to the pages, the cover cannot be removed from the pages, and forever remains a representation of the book, whose real data is inside. This is exactly what we mean when we bind a variable to a value in XQuery. A variable is a convenient way of representing the value it is bound to.

Let's explore a concrete example. Imagine you're writing a long XQuery expression, and it's starting to feel too complex as is. You decide to split it into smaller units to keep your sanity. Remember the example from the last chapter when we wanted to confirm the length of an ISBN number? We used a function to remove the dash and then another to get the length:

```
fn:string-length( fn:replace("978-0300137231", "-", "") )
```

This expression is completely valid, but the nested parentheses make it somewhat hard to read. Also, if you wanted to replace the current ISBN-13 with another one, you'd have to type carefully to avoid making an error. This means that it is not very modular, or readily reusable for other scenarios.

Here's where a FLWOR expression can help. We can use a FLWOR expression to bind the key values in question to variables, making the expression cleaner and easier to read:

```
let $isbn := "978-0300137231"
let $isbn-without-dash := fn:replace($isbn, "-", "")
return
  fn:string-length($isbn-without-dash)
```

There's a lot happening here, so let's look at each line carefully. On the first line, we bind a variable called $isbn to the ISBN-13 value. We do this with a let clause, the "L" from the FLWOR acronym. In plain English, we "let" the variable $isbn be bound to the ISBN.

What is the purpose of the dollar sign ($) in $isbn? Variables in XQuery always start with a dollar sign, followed by an expanded qualified name, or EQName. Don't worry about what EQName means right now. You should just name your XQuery variables as you would name your XML elements and you'll be fine; they share many of the same flexible naming rules. What you decide to call a variable is completely up to you. If you're talking about ISBNs, it makes sense to call the variable $isbn. If you're talking about poetry, you can name a variable $poem. Call them whatever makes the most sense to you.

You might also wonder about the := symbol between the variable name and the value. This symbol actually has no formal name in XQuery, but we decided to give it a name in this book because it's used so often in the language: the variable binding symbol. It is used in all clauses when values are bound to variables.

Why does the variable binding symbol include a colon and an equal sign (:=) rather than just an equal sign (=)? After all, algebra and some other programming languages use the equal sign for assigning values to variables: y = x + 1. XQuery adopted this := symbol for binding variables because the language was already using the equal sign for general comparisons. What is a general comparison in XQuery? Well, if you enter 2 + 2 = 4 into your XQuery processor, it will return true(). It is telling you that you are correct: two plus two does equal four. If you enter 2 + 2 = 5, it will tell you false(): these are not the same values. Thus, when we use the = sign, we are asking the processor to compare two values and tell us if they are identical or not. Compare this to the very different operation we described above, binding the book's ISBN to the variable $isbn. Instead of asking a question—“Are these two values identical?”—we are stating, “I want to bind my ISBN to the variable $isbn.” Before long you’ll get the hang of it. Anytime you want to use a let clause, you will always use the := symbol. But anytime you want to compare two values, you’ll use the = symbol or one of the other comparison operators.

Moving to the second line, we have another let clause. We can use as many let clauses as we need in a FLWOR expression. This second let clause binds the outcome of the function fn:replace() to another variable, $isbn-without-dash. Note that variables have to be bound before they can be used; we cannot swap lines one and two.

Finally, we end the FLWOR expression with a return clause. Every FLWOR expression must have a return clause. This follows from the fundamental principle of XQuery and functional programming in general that expressions must always return a value. If you see a let, then a return is never far ahead. In our query, we return the value produced by applying the fn:string-length() function to the variable $isbn-without-dash. The answer is “13”, of course.

This query is three lines longer than the first, but it is better: the variable names narrate our logic more clearly than before, and splitting the steps into lines makes the code easier to read.

### 5.3.2 Iterating over Variables

What else can we use FLWOR expressions for? Let’s say we want to return a formatted report of the ISBNs for each of the books in a bibliographic database. We could write two let clauses to bind the two ISBNs in our sample XML document from chapter four, assuming that we’d placed that sample in a variable called $book (not repeated here):

```
let $isbn1 := $book/identifier[1]
let $isbn2 := $book/identifier[2]
return
(
    fn:concat( fn:string($isbn1/@type), $isbn1/text() ),
    fn:concat( fn:string($isbn2/@type), $isbn2/text() )
)
```
