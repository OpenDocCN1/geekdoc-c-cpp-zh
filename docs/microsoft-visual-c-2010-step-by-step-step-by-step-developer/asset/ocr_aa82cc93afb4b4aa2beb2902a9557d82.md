# # Boolean Expressions Only, Please!

The expression in an `if` statement must be enclosed in parentheses. Additionally, the expression must be a Boolean expression. In some other languages (notably C and C++), you can write an integer expression, and the compiler will silently convert the integer value to `true` (nonzero) or `false` (0). C# does not support this behavior, and the compiler reports an error if you write such an expression.

If you accidentally specify the assignment operator, `=`, instead of the equality test operator, `==`, in an `if` statement, the C# compiler recognizes your mistake and refuses to compile your code. For example:

```
int seconds;
...
if (seconds = 59) // compile-time error
...
if (seconds == 59) // ok
```

Accidental assignments were another common source of bugs in C and C++ programs, which would silently convert the value assigned (59) to a Boolean expression (with anything nonzero considered to be true), with the result that the code following the `if` statement would be performed every time.

Incidentally, you can use a Boolean variable as the expression for an `if` statement, although it must still be enclosed in parentheses, as shown in this example:

```
bool inWord;
...
if (inWord == true) // ok, but not commonly used
...
if (inWord) // more common and considered better style
```

# ## Using Blocks to Group Statements

Notice that the syntax of the `if` statement shown earlier specifies a single statement after the `if (boolExpression)` and a single statement after the `else` keyword. Sometimes, you'll want to perform more than one statement when a Boolean expression is true. You can group the statements inside a new method and then call the new method, but a simpler solution is to group the statements inside a **block**. A block is simply a sequence of statements grouped between an opening brace and a closing brace. A block also starts a new scope. You can define variables inside a block, but they will disappear at the end of the block.