type, in this case, a string. The syntax for casting data into a string is xs:string("Hello!"). This isn't particularly useful except when you're converting between other types of data. If you want to turn an integer like 1 into a string, you can make that conversion by using xs:string(1). Finally, there's a function called fn:string() that takes data and returns its representation as a string. Recall that we used this function in chapter four to obtain the string value of an attribute:

```
$identifier/@type/fn:string()
```

There are also functions in XQuery for combining strings in various ways. A common scenario is when you need to combine data in a variable with a fixed string. Let's say you want to indicate how many books are contained in a database. You can write a function to count the data in a collection and bind it to a variable. For the sake of argument, let's assume that you've bound that value—say 100—to the variable $book-count. We now want to present the result to our users in a friendly fashion. We might concatenate that information with the concatenation operator, which consists of two vertical bars (||).

```
"You have " || $book-count || " books in the database."
```

We could also use the fn:concat() expression, which we first learned about in chapter four. This is an unusual function because it takes any number of arguments, from two to infinity. That is, it allows you to concatenate any number of individual strings. Rewriting our example above using fn:concat() produces this:

```
fn:concat("You have ", $book-count, " books in the database.")
```

A common misunderstanding among beginners arises from the difference between the functions fn:concat() and fn:string-join(). As we have seen, the first takes any number of arguments from two to infinity, and returns a string. The key is that all arguments to fn:concat() must be of type xs:anyAtomicType. That is, they must be