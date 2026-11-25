Our parser reads the tokens from left to right, just like we type them and read them. Let's try something really simply: Is 2 an expression?

2 is a floating-point-literal which is a Number which is a Primary which is a Term which is an Expression

So yes, according to our grammar, 2 is an expression.

Let's try something a bit more complicated: Is 2+3 an Expression? Naturally, much of the reasoning is the same as for 2:

Next, we see a * :

+   - is the left-hand side an Expression? Yes, 2 is an Expression.
+   - is the right-hand side of the + a Term? Yes, 3 is a Term.

The real reason we are interested in grammars is that they can solve our problem of how to correctly parse expressions with both + and *, so let's try 45+11.5*7. However, “playing computer” following the rules in detail as we did above is tedious, so let's skip some of the intermediate steps that we have already gone through for 2 and 2+3. Obviously, 45, 11.5, and 7 are all floating-point-literals which are Numbers, which are Primaries, so we can ignore all rules below Primary. So we get:

+   1. 45 is an Expression followed by a +, so we look for a Term to finish the Expression+Term rule.
+   2. 11.5 is a Term followed by *, so we look for a Primary to finish the Term+Primary rule. Yes, 11.5*7 is a Term.
+   3. Now we can see that 45+11.5*7 is an Expression according to the Expression+Term rule. In particular, it is an Expression that first does the multiplication 11.5*7 and then the addition 45+11.5*7, just as if we had written 45+(11.5*7).

You may find this logic hard to follow at first but simple grammars are not particularly hard to understand. However, we are not really trying to teach you to understand 2+3 or 45+11.5*7. Obviously, you know that already. We are trying to find a way for the computer to “understand” 45+11.5*7 and all the other complicated expressions you might give it to evaluate. Actually, complicated grammars are not fit for humans to read, but computers are good at it. They follow grammar rules quickly and correctly for the greatest of ease. Following precise rules is exactly what computers are good at.

# 5.4.2 Writing a grammar

How did we pick those expression grammar rules? “Experience” is the honest answer. The way we do it is simply the way people usually write expression grammars. However, writing a simple grammar is pretty straightforward: we need to know how to

+   1. Distinguish a rule from a token
+   2. Put one rule after another (sequencing)
+   3. Express alternative patterns (alternation)
+   4. Express a repeating pattern (repetition)
+   5. Recognize the grammar rule to start with

Different textbooks and different parser systems use different notational conventions and different terminology. For example, some call tokens terminals and rules non-terminals or productions. We simply put tokens in (double) quotes and start with the first rule. Alternatives are put on separate lines. For example: