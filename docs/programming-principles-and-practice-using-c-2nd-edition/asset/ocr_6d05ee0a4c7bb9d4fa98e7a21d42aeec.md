Different textbooks and different parser systems use different notational conventions and different terminology. For example, some call tokens *terminals* and rules *non-terminals* or *productions*. We simply put tokens in (double quotes) and start with the first rule. Alternatives are put on separate lines. For example:

```
List:
"(" Sequence ")"
Sequence:
    Element
    Element "," Sequence
Element:
    "A"
    "B"
```

So a Sequence is either an Element or an Element followed by a Sequence using a comma for separation. An Element is either the letter A or the letter B. A List is a Sequence in “curly brackets.” We can generate these Lists (how?):

+   { A }
+   { B }
+   { A,B }
+   { A,A,A,A,B }

However, these are not Lists (why not):

+   { }
+   A
+   { A,A,A,A,B
+   { A,A,C,A,B }
+   { A B C }
+   { A,A,A,A,B, }

This sequence rule is not one you learned in kindergarten or have hardwired into your brain, but it is still not rocket science. See §7.4 and §7.8.1 for examples of how we work with a grammar to express syntactic ideas.

# 6.5 Turning a grammar into code

There are many ways of getting a computer to follow a grammar. We’ll use the simplest one: we simply write one function for each grammar rule and use our type Token to represent tokens. A program that implements a grammar is often called a *parser*.