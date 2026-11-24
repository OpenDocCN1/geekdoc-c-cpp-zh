
After tokens have been produced, the program must ensure that complete expressions are understood correctly. For example, we know that 45+11.5*7 means 45+(11.5*7) and not (45+11.5)*7, but how do we teach the program that useful rule (division binds tighter than addition)? The standard answer is that we write a grammar defining the syntax of our input and then write a program that implements the rules of that grammar. For example:

```
// a simple expression grammar:

Expression:
    Term
    Expression "+" Term       // addition
    Expression "-" Term       // subtraction

Term:
    Primary
    Term "*" Primary          // multiplication
    Term "/" Primary          // division
    Term "%" Primary          // remainder (modulo)

Primary:
    Number
    "(" Expression ")"        // grouping

Number:
    floating-point-literal
```

This is a set of simple rules. The last rule is read “A Number is a floating-point-literal.” The next-to-last rule says, “A Primary is a Number or ‘(’ followed by an Expression followed by ‘)’.” The rules for Expression and Term are similar; each is defined in terms of one of the rules that follow.

As seen in §6.3.2, our tokens – as borrowed from the C++ definition – are

- floating-point-literal (as defined by C++, e.g., 3.14, 0.2742e, or 42)
- +, -, *, /, % (the operators)
- (, ) (the parentheses)

From our first tentative pseudo code to this approach using tokens and a grammar is actually a huge conceptual jump. It’s the kind of jump we hope for but rarely manage without help. This is what experience, the literature, and Mentors are for.

At first glance, a grammar probably looks like complete nonsense. Technical notation often does. However, please keep in mind that it is a general and elegant (as you will eventually appreciate) notation for something you have been able to do since middle school (or earlier). You have no problem calculating 1–2*3 and 1+2-3 and 3*2+4/2. It seems hardwired in your brain. However, could you explain how you do it? Could you explain it well enough for someone who had never seen conventional arithmetic to grasp? Could you do so for every combination of operators and operands? To articulate an explanation in sufficient detail and precisely enough for a computer to understand, we need a notation – and a grammar is a most powerful and conventional tool for that.

How do you read a grammar? Basically, given some input, you start with the “top rule,” Expression, and search through the rules to find a match for the tokens as they are read. Reading a stream of tokens according to a grammar is called parsing, and a program that does that is often called a parser or a syntax analyzer. Our parser reads the tokens from left to right, just like we type them and read them. Let’s try something really simple: Is 2 an expression?

- 1. An Expression must be a Term or end with a Term. That Term must be a Primary or end with a Primary. That Primary must start with a ( or be a Number. Obviously, 2 is not a (, but a floating-point-literal, which is a Number, which is a Primary.

- 2. That Primary (the Number 2) isn’t preceded by a /, *, or %, so it is a complete Term (rather than the end of a /, *, or % expression).

- 3. That Term (the Primary 2) isn’t preceded by a + or –, so it is a complete Expression (rather than the end of a + or – expression).

So yes, according to our grammar, 2 is an expression. We can illustrate the progression through the grammar like this:

![](img/49d35ebf4730bbc1eb58f55e21a5a5d7_217_0.png)

This represents the path we followed through the definitions. Retracing our path, we can say that 2 is an Expression because 2 is a floating-point-literal, which is a Number, which is a Primary, which is a Term, which is an Expression. Let's try something a bit more complicated: Is 2+3 an Expression? Naturally, much of the reasoning is the same as for 2:

- 1. An Expression must be a Term or end with a Term, which must be a Primary or end with a Primary, and a Primary must start with a ( or be a Number. Obviously 2 is not a ( but it is a floating-point-literal, which is a Number, which is a Primary.

- 2. That Primary (the Number 2) isn't preceded by a /, *, or %, so it is a complete Term (rather than the end of a /, *, or % expression).

- 3. That Term (the Primary 2) is followed by a +, so it is the end of the first part of an Expression and we must look for the Term after the +. In exactly the same way as we found that 2 was a Term, we find that 3 is a Term. Since 3 is not followed by a + or -, it is a complete Term (rather than the first part of a + or - Expression). Therefore, 2+3 matches the Expression + Term rule and is an Expression.

Again, we can illustrate this reasoning graphically (again leaving out the floating-point-literal to Number rule to simplify):

![](img/49d35ebf4730bbc1eb58f55e21a5a5d7_218_0.png)

This represents the path we followed through the definitions. Retracing our path, we can say that 2+3 is an Expression because 2 is a term which is an Expression, 3 is a Term, and an Expression followed by + followed by a Term is an Expression.

The real reason we are interested in grammars is that they can solve our problem of how to correctly parse expressions with both + and *, so let's try 45+11.5*7. However, “playing computer” following the rules in detail as we did above is tedious, so let’s skip some of the intermediate steps that we have already gone through for 2 and 2+3. Obviously, 45, 11.5, and 7 are all floating-point-literals which are Numbers, which are Primaries, so we can ignore all rules below Primary. So we get:

- 1. 45 is an Expression followed by a +, so we look for a Term to finish the Expression + Term rule.

- 2. 11.5 is a Term followed by *, so we look for a Primary to finish the Term * Primary rule.

- 3. 7 is Primary, so 11.5*7 is a Term according to the Term * Primary rule. Now we can see that 45+11.5*7 is an Expression according to the Expression + Term rule. In particular, it is an Expression that first does the multiplication 11.5*7 and then the addition 45+11.5*7, just as if we had written 45+(11.5*7).

Again, we can illustrate this reasoning graphically (again leaving out the floating-point-literal to Number rule to simplify):

![](img/49d35ebf4730bbc1eb58f55e21a5a5d7_219_0.png)

Again, this represents the path we followed through the definitions. Note how the Term * Primary rule ensures that 11.5 is multiplied by 7 rather than added to 45.

You may find this logic hard to follow at first, but many humans do read grammars, and simple grammars are not hard to understand. However, we were not really trying to teach *you* to understand 2+2 or 45+11.5*7. Obviously, you knew that already. We were trying to find a way for the computer to “understand” 45+11.5*7 and all the other complicated expressions you might give it to evaluate. Actually, complicated grammars are not fit for humans to read, but computers are good at it. They follow such grammar rules quickly and correctly with the greatest of ease. Following precise rules is exactly what computers are good at.

## 6.4.1 A detour: English grammar

If you have never before worked with grammars, we expect that your head is now spinning. In fact, it may be spinning even if you have seen a grammar before, but take a look at the following grammar for a very small subset of English:

```
Sentence:
Noun Verb // e.g., C++ rules
Sentence Conjunction Sentence // e.g., Birds fly but fish swim
Conjunction:
"and"
"or"
"but"
Noun:
"birds"
"fish"
"C++"
Verb:
"rules"
"fly"
"swim"
```

A sentence is built from parts of speech (e.g., nouns, verbs, and conjunctions). A sentence can be parsed according to these rules to determine which words are nouns, verbs, etc. This simple grammar also includes semantically meaningless sentences such as “C++ fly and birds rules,” but fixing that is a different matter belonging in a far more advanced book.

Many have been taught/shown such rules in middle school or in foreign language class (e.g., English classes). These grammar rules are very fundamental. In fact, there are serious neurological arguments for such rules being hardwired into our brains!
