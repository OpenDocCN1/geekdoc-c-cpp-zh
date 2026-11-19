with a call to `toDouble`. The other two productions follow the `^^` with partial functions that get converted to full functions for us. Each of these has a case that match a number followed by a tilde and a list. The number will be the result of the first `term` or `factor`. The list will be the result of `rep`, which is a `List` [String,Double]. To get an answer, we need to run through the list accumulating a value. At each step, the proper operation should be applied to the current value and the parse of what follows the operator. This can be done in short form using `foldLeft`. Note that the `*` type works with infix pattern matching and has `1` and `2` methods like a tuple for getting to the first and second elements.

The parser for `factor` throws in something else to keep this code compact. It uses operators where `^` or `>` is put before or after the `^^`. These operators give you a shorthand way of ignoring parts of the match in the output. The direction the arrow points is toward the thing you actually care about. Without these, we would have had to follow that last case with a `^^` operator and a function that pulls off the parentheses and discards them. With these changes, you can run this program and see that now the output is 13.0.

Compare this to our original recursive parser that worked with these same operations and you will find that this is significantly shorter. However, this version is also completely opaque to anyone who is not familiar with CF grammars or combinator parsers.

There are, of course, many other options and possibilities with combinator parsers. Looking through the API at classes such as `scala.util.parser.combinator.Parsers` and `scala.util.parser.combinator.Parsers.Parser` can give you a quick view of some of the possibilities.

# 30.4 Project Integration

Now it is time to put everything together, including some concepts from the last chapter. The `FormulaAP` class can be expanded to parse a tree instead of a `Double`. This will allow the use of variables with good speed. To show the true power of the combinator parsers, this implementation will include not only the four basic math operations and a few extra functions, it will also include exponentiation and an `if` conditional. These two features present interesting challenges. Exponentiation is left associative while the other operators are right associative. In order to have an `if`, we have to have comparison operators that give back Booleans. It would also be nice to have the standard Boolean operators as well. All of this needs to be integrated into a system that preserves proper order of operation. To start off, we need to develop a CF grammar that will parse this little language that we are trying to implement. Here is the one we will use in the code.

```
cond ::= "if" bform ")" cond "else" cond | form
form ::= term (("+" | "-") term)
term ::= exp ((" * " | " / ") exp)
exp ::= func ("^" func)
func ::= "sin" | "cos" | "tan" | "sqrt" | "(" cond ")" | factor
factor ::= floatingPointNumber | "(" form ")"
bform ::= bterm ("||" bterm)
```

6This grammar consists of some of those elements that go beyond the scope of this book. For example, if you change the first production to `cond ::= form "if" bform ")" cond "else" cond` it runs into problems because the string "if" is a valid identifier which matches `form`.