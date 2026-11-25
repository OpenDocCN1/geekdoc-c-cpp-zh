45+(11.5/7) and not (45+11.5)/7, but how do we teach the program that useful rule (division “binds tighter” than addition)? The standard answer is that we write a grammar defining the syntax of our input and then write a program that implements the rules of that grammar. For example:

```
// a simple expression grammar:

Expression:
    Term
    Expression "+" Term    // addition
    Expression "-" Term    // subtraction

Term:
    Primary
    Term "*" Primary        // multiplication
    Term "/" Primary        // division
    Term "%" Primary        // remainder (modulo)

Primary:
    Number
    "(" Expression ")"      // grouping

Number:
    floating-point-literal
```

This is a set of simple rules. The last rule is read “A Number is a floating-point-literal.” The next-to-last rule says, “A Primary is a Number or “(” followed by an Expression followed by “)”. The rules for Expression and Term are similar: each is defined in terms of one of the rules that follow.

+   As seen in §6.3.2, our tokens – as borrowed from the C++ definition – are
+   * floating-point-literal (as defined by C++, e.g., 3.14, 0.2742e, or 42)
+   * +, -, *, /, % (the operators)
+   * (,) (the parentheses)

From our first tentative pseudo code to this approach, using tokens and a grammar is actually a huge conceptual jump. It’s the kind of jump we hope for but rarely manage without help. This is what experience, the literature, and Mentors are for. At first glance, a grammar probably looks like complete nonsense. Technical notation often does. However, please keep in mind that it is a general and elegant (as you will eventually appreciate) notation for something you have been able to do since middle school (or earlier). You have no problem calculating 1–2*3 and 1+2–3 and 3*2/4*2. It seems hardwired in your brain. However, could you explain how you do it? Could you explain it well enough for someone who had never seen conventional arithmetic to grasp? Could you do so for every combination of