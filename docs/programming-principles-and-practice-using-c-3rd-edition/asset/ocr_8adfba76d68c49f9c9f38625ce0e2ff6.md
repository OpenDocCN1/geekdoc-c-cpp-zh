implements the rules of that grammar. For example:

```
// a simple expression grammar:
Expression:
    Term
    Expression "+" Term   // addition
    Expression "-" Term   // subtraction
Term:
    Primary
    Term "*" Primary      // multiplication
    Term "/" Primary      // division
    Term "%" Primary      // remainder (modulo)
Primary:
    Number
    "(" Expression ")"    // grouping
Number:
    floating-point-literal
```

This is a set of simple rules. The last rule is read “A Number is a floating-point-literal.” The next-to-last rule says, “A Primary is a Number or a “(” followed by an Expression followed by a “)”. The rules for Expression and Term are similar; each is defined in terms of rules and tokens.

As seen in §5.3.2, our tokens – as borrowed from the C++ definition – are

+   * floating-point-literal (as defined by C++, e.g., 3.14, 0.274e2, or 42)
+   * +, -, *, /, % (the operators)
+   * (, ) (the parentheses)

From our first tentative pseudo code to this approach, using tokens and a grammar is actually a huge conceptual jump. It’s the kind of jump we hope for but rarely manage without help. This is what experience, the literature, and Mentors are for.

At first glance, a grammar probably looks like complete nonsense. Technical notation often does. However, please keep in mind that it is a general and elegant (as you will eventually appreciate) notation for something you have been able to do since middle school (or earlier). You have no problem calculating 1–2+3 and 1+2–3 and 3*2+4/2. It seems hardwired in your brain. However, could you explain how you do it? Could you explain it well enough for someone who had never seen conventional arithmetic to grasp? Could you do so for every combination of operators and operands? To articulate an explanation in sufficient detail and precisely enough for a computer to understand, we need a notation – and a grammar is a most powerful and conventional tool for that.

How do we read a grammar? Basically, given some input, we start with the “top rule.” Expression, and search through the rules to find a match for the tokens as they are read. That strategy is called top-down. Alternatively, we can look at a token and see which grammar rules might make sense, then look at the next token to see which still makes sense until we find a unique answer. That strategy is called bottom-up.

Reading a stream of tokens according to a grammar is called parsing, and a program that does that is often called a parser or syntax analyzer. There are thick books written about how to express grammars and how to write parsers for them. There are programs, parser generators, for generating parsers from grammars. However, our topic here is programming and we deliberately middle along without a deep understanding of parser theory, exploring design and programming techniques.