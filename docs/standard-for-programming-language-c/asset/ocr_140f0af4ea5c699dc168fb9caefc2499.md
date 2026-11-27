# 6.6.1 The break statement

The break statement shall occur only in an *iteration-statement* or a *switch statement* and causes termination of the smallest enclosing *iteration-statement* or *switch statement*; control passes to the statement following the terminated statement, if any.

# 6.6.2 The continue statement

The continue statement shall occur only in an *iteration-statement* and causes control to pass to the loop-continuation portion of the smallest enclosing *iteration-statement*, that is, to the end of the loop. More precisely, in each of the statements

```
while (foo) {             do {                    for (;;) {
{                         {                         {
  // ...                      // ...                      // ...
}                         }                         }
contin ;                  contin ;                  contin ;
}                         } while (foo);              }
```

a continue not contained in an enclosing iteration statement is equivalent to goto contin.

# 6.6.3 The return statement

A function returns to its caller by the *return* statement.

The *expr-or-braced-init-list* of a return statement is called its operand. A return statement with no operand shall be used only in a function whose return type is *cv void*, a constructor (12.1), or a destructor (12.4). A return statement with an operand of type *void* shall be used only in a function whose return type is *cv void*. A return statement with any other operand shall be used only in a function whose return type is not *cv void*; the return statement initializes the glvalue result or prvalue result object of the (explicit or implicit) function call by copy-initialization (8.6) from the operand. [Note: A return statement can involve an invocation of a constructor to perform a copy or move of the operand if it is not a prvalue or if its type differs from the return type of the function. A copy operation associated with a return statement may be elided or converted to a move operation if an automatic storage duration variable is returned (12.8). —end note] [Example:

```
std::pair<std::string,int> f(const char* p, int x) {
  return {p,x};
}
```

— end example] Flowing off the end of a constructor, a destructor, or a function with a *cv void* return type is equivalent to a *return* with no operand. Otherwise, flowing off the end of a function other than *main* (3.6.1) results in undefined behavior.

The copy-initialization of the result of the call is sequenced before the destruction of temporaries at the end of the full-expression established by the operand of the return statement, which, in turn, is sequenced before the destruction of local variables (6.6) of the block enclosing the return statement.

# 6.6.4 The goto statement

The *goto* statement unconditionally transfers control to the statement labeled by the identifier. The identifier shall be a label (6.1) located in the current function.

# 6.7 Declaration statement

A declaration statement introduces one or more new identifiers into a block; it has the form

```
declaration-statement:
  block-declaration
```

If an identifier introduced by a declaration was previously declared in an outer block, the outer declaration is hidden for the remainder of the block, after which it resumes its force.