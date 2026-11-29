
evaluates to “XQuery”, since “X” is the eighth character in the string.

| Letter | I | _ | l | o | v | e | _ | X | Q | u | e | r | y |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Position | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 |

This function’s second signature adds one more argument, a length for the substring, measured in the number of characters:

```
fn:substring($sourceString as xs:string?,
$start as xs:double,
$length as xs:double)
```

Using this form of the function, we can write a different version of the function to extract just the word “love”. In this case, we start at the third character and take a substring of four characters.

```
fn:substring("I love XQuery", 3, 4)
```

The concept of writing different signatures for functions with the same name is called overloading in programming parlance. While this concept might seem confusing at first, it actually promotes the conciseness of the built-in function library. If functions could not be overloaded, then there would have to be distinct names for every variation, like substring-of-length() for a hypothetical variant function that supports the $length argument. This proliferation of functions would make the library messy and hard to navigate. Just remember to review the different signatures of a function as you plan your XQuery program.

The built-in function library breaks functions into categories with related areas of application. When teaching XQuery to beginners, we often ask students to select one of these categories—numbers, strings, booleans, durations, dates and times, nodes, and sequences, among others—and take a couple functions for a spin. Let’s look at some of the functions for sequences. Remember that you construct a sequence in XQuery by joining together items, separated by commas, inside a set of parentheses. Let’s start exploring sequence functions with this example sequence of cities:

```
("New York", "Paris", "Tokyo", "Buenos Aires")
```

Two simple functions that work with sequences are fn:head() and fn:tail(). The signature for the former is

```
fn:head($arg as item()*) as item()?
```

In plain English, this function takes a sequence of any number of items and returns a single item, which might be empty. In other words, the fn:head() function returns the first item in the sequence given to it. For example,

```
fn:head(("New York", "Paris", "Tokyo", "Buenos Aires"))
```

evaluates to "New York". If you are wondering why we have two sets of parentheses, remember that we are passing in a sequence to a function. The inner set of parentheses encloses the items in our sequence. The outer set encloses the sequence itself.

The fn:tail() function does the inverse of fn:head(). Its signature is

```
fn:tail($arg as item()*) as item()*
```

This function takes a sequence of items as an argument and returns a sequence of zero or more items. In other words, fn:tail() removes the first item in the sequence given to it and returns the remaining items. Thus,

```
fn:tail(("New York", "Paris", "Tokyo", "Buenos Aires"))
```

evaluates to the sequence ("Paris", "Tokyo", "Buenos Aires"). As you might expect, the head and tail functions work very handy together.

What if you wanted to find the position of Tokyo in the sequence above? You could use a function called fn:index-of(), which has two signatures. We'll use this two-argument variant: fn:index-of($seq as xs:AnyAtomicType*, $search as xs:anyAtomicType) as xs:integer*. The first argument takes a sequence of xs:anyAtomicType values, a data type that includes numbers, strings, dates, and other so-called *atomic types*. The second argument is a single xs:anyAtomicType that specifies the item in the sequence for which we’re looking. To find Tokyo in our sequence, we’d write:

```
fn:index-of(("New York", "Paris", "Tokyo", "Buenos Aires"), "Tokyo")
```

We get 3 in response, since Tokyo is the third item in the sequence. Note that XQuery counts sequences starting from one, not zero, in contrast to many other programming languages. We can test that we got the right answer by filtering our sequence with a positional predicate.

```
("New York", "Paris", "Tokyo", "Buenos Aires") [3]
```

And, as we expected, we get “Tokyo” in response.

For position-based filtering any more complex than this, recall that we learned in chapter four how to use the fn:position() function in predicates to filter against a sequence of positions. To return “New York” and “Tokyo”, we would enter:

```
("New York", "Paris", "Tokyo", "Buenos Aires") [position() = (1, 3)]
```

The fn:subsequence() function is useful for selecting segments of a sequence by position number. This function has the signature fn:subsequence($sourceSeq as item()*, $startingLoc as xs:double) as item()*. The first argument is the source sequence, and the second is the starting location within the source sequence (a pattern much like that seen above with fn:substring()). To return “Tokyo” and “Buenos Aires” (and, indeed, any additional cities were the sequence to be longer, enter

```
fn:subsequence(("New York", "Paris", "Tokyo", "Buenos Aires"), 3)
```

This function also comes in an overloaded variant form, with a third argument, $length as xs:double, the length (number of items) to include in the subsequence. This variant lets you limit the length of the subsequence to a specific number of items. To return just “Paris” and “Tokyo,” try

```
fn:subsequence(("New York", "Paris", "Tokyo", "Buenos Aires"), 2, 2)
```

Here, the subsequence begins at Paris, because it is the second position in the source sequence. The subsequence then includes two items, counting the first, resulting in “Paris” and “Tokyo”.

We could continue reviewing all of the built-in functions, but there’s no need (or room) to walk through all the functions in the standard library. The bottom line is that XQuery comes with lots of useful functions, and you should get to know them by taking each one for a spin.

The XQuery processor that you use will also come with so-called extension functions, functions that are not built in to the language. While there are many built-in functions, the language’s designers consciously limited the built-in function library to providing certain core operations. This leaves many other areas for XQuery implementations to offer as extension functions. To promote interoperability of XQuery code across XQuery implementations, community groups have arisen to develop cross-platform function libraries. The EXPath community provides cross-platform function libraries for accessing the file system, sending HTTP requests, working with binary files, and performing cryptography. Despite such initiatives, there will likely always be implementation-specific extension functions that do not make it into a cross-platform standard, particularly as they relate to database indexing and system maintenance. This might seem messy, but this freedom gives XQuery implementations space in which to meet their users’ needs, innovate, and advance the field.

### 6.2 Writing Your Own Functions

XQuery doesn't limit you to built-in functions or to the extension functions supplied by your XQuery processor. You can write your own functions to expand the features of XQuery. Functions that you write are called, sensibly enough, user-defined functions. Writing your own functions provides a way to organize your programs. While you can write XQuery programs using complex series of nested expressions, it's generally not a good idea because it makes your code hard to read and understand. A better pattern is to break apart your code into smaller functions that interact with one another to accomplish your result. Not only does encapsulating your code in functions make your program easier to read, it also promotes reuse, since you can draw on those functions easily from other programs that you write. In this section, we'll teach you the basics of writing your own functions. In the following section, we'll show you how to make them reusable in other programs and, potentially, in programs that other people will write.

So what is a user-defined function? At its most basic, it is a function for which you define the signature, indicating what information it accepts and what information it returns. Of course, you are also responsible for writing the code that transforms the incoming information into the outgoing information.

Let's write a user-defined function that takes two things—a title and a subtitle—and returns a TEI `<title>` element that combines the two titles. For example, if the inputs to our functions are “Citizens at Last” (as title) and “The Woman Suffrage Movement in Texas” (as subtitle), the output will be the following TEI element.

```xml
<title type="full" xmlns="http://www.tei-c.org/ns/1.0">
  <title type="main">Citizens at Last</title>
  <title type="sub">The Woman Suffrage Movement in Texas</title>
</title>
```

Our job is to write a function that takes those inputs and produces the intended output.
