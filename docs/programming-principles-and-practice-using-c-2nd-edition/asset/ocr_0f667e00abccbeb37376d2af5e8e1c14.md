# 6.5.1 Implementing grammar rules

To implement our calculator, we need four functions: one to read tokens plus one for each rule in our grammar:

```
get_token()    // read characters and compose tokens
                   // uses cin
expression()   // deal with + and –
                   // calls term() and get_token()
term()         // deal with *, /, and %
                   // calls primary() and get_token()
primary()      // deal with numbers and parentheses
                   // calls expression() and get_token()
```

Note: Each function deals with a specific part of an expression and leaves everything else to other functions; this radically simplifies each function. This is much like a group of humans dealing with problems by letting each person handle problems in his or her own specialty, handling all other problems over to colleagues.

What should these functions actually do? Each function should call other grammar functions according to the grammar rule it is implementing and get_token() where a token is required in a rule. For example, when primary() tries to follow the (Expression) rule, it must call

```
get_token()    // to deal with ( and )
expression()   // to deal with Expression
```

What should such parsing functions return? How about the answer we really wanted? For example, for 2+3, expression() could return 5. After all, the information is all there. That’s what we’ll try! Doing so will save us from answering one of the hardest questions from our list: “How do I represent 45+57 as data so that I can evaluate it?” Instead of storing a representation of 45+57 in memory, we simply evaluate it as we read it from input. This little idea is really a major breakthrough: It will keep the program at a quarter of the size it would have been had we had expression() return something complicated for later evaluation. We just saved ourselves about 80% of the work.

The “odd man out” is get_token(): because it deals with tokens, not expressions, it can’t return the value of a sub-expression. For example, + and ( are not expressions. So, it must return a Token. We conclude that we want

```
// functions to match the grammar rules:
Token get_token()    // read characters and compose tokens
double expression()  // deal with + and –
```