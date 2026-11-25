```
List:
""Sequence ""
Sequence:
Element
Element "" Sequence
Element:
"A"
"B"
```

So a Sequence is either an Element or an Element followed by a Sequence using a comma for separation. An Element is either the letter A or the letter B. A List is a Sequence in curly brackets." We can generate these Lists (how?):

+   - { A }
+   - { B }
+   - { A,B }
+   - { A,A,A,A,B }

However, these are not Lists (why not?):

+   - [ ]
+   - A
+   - { A,A,A,A,B
+   - { A,A,C,A,B }
+   - { A B C }
+   - { A,A,A,A,B, }

This sequence rule is not one you learned in kindergarten or have hardwired into your brain, but it is still not rocket science. See §6.4 and §6.8.1 for examples of how we work with a grammar to express syntactic ideas.

# 5.5 Turning a grammar into code

There are many ways of getting a computer to follow a grammar. We'll use the simplest one: we simply write one function for each grammar rule and use our type Token to represent tokens. A program that implements a grammar is often called a parser.

# 5.5.1 Implementing grammar rules

To implement our calculator, we need four functions: one to read tokens plus one for each rule in our grammar:

```
get_token() // read characters and compose tokens; uses cin
expression() // deal with + and -; calls term() and get_token()
term() // deal with *, /, and %; calls primary() and get_token()
primary() // deal with numbers and parentheses; calls expression() and get_token()
```

Note: Each function deals with a specific part of an expression and leaves everything else to other functions; this radically simplifies each function. This is much like a group of humans dealing with problems by letting each person handle problems in his or her own specialty, handing all other