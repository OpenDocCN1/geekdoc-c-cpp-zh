```
<clause> ::= <fact> | <rule>
<fact> ::= <term> .
<rule> ::= <term> :- <termlist> .
<termlist> ::= <term> | <term> , <termlist>
```

Full Prolog has a bit more syntax than this, but not very much. It is syntactically a very simple language.

# 19.5 The Two Faces of Prolog

You have seen that Prolog rules say how to prove something; to prove the head, prove the conditions. Chapter 20 will discuss further Prolog's model of execution. When you understand Prolog's model of execution and you know what rules and facts are in a program (and in what order), you can predict exactly what will happen for any query.

That is one way of thinking of Prolog—a procedural way of thinking of it. But one of the charms of Prolog is that there is another, purely logical side to the story. Instead of thinking of rules as instructions on how to prove something, you can just focus on their logical content. For instance, consider the greatgrandparent rule again:

```
greatgrandparent(GGP, GGC) :-
    parent(GGP, GP), parent(GP, P), parent(P, GGC).
```

Procedurally, this is described as a recipe for proving greatgrandparent queries:

+   To prove greatgrandparent(GGP, GGC), find some GP and P for which you can prove parent(GGP, GP), then parent(GP, P), and then parent(P, GGC).

Focusing on its logical content, it can be described instead as an assertion that relates parent facts to greatgrandparent facts by implication:

+   For all bindings of GGP, GP, P, and GGC, if parent(GGP, GP) and parent(GP, P) and parent(P, GGC) are true, then greatgrandparent(GGP, GGC) is true.

In the mathematical language of first-order logic, this can be written as

```
∀GGP,GP,GGC . parent(GGP,GP) ^ parent(GP,P) ^ parent(P,GGC)
=> greatgrandparent(GGP,GGC)
```