Prolog definition of val1. It would have to include definitions of predicates to evaluate integer constants and to perform addition and multiplication, without using the corresponding non-portable parts of Prolog. It would be much more complicated, but it is possible. But a deeper problem is lurking here. Defining the semantics of Language One programs by giving a Prolog program to evaluate them, even a perfectly portable Prolog program, begs the question: what is the semantics of Prolog? Using Prolog in Language One’s definition assumes that Prolog’s semantics is given and that the reader understands it. This is probably not a wise move. The semantics of Prolog is challenging to define, even informally. In general, all attempts at defining formal semantics have this meta-definition problem: the skeptical reader can always ask, “What is the semantics of the notation you are using to define your programming-language semantics?” Although always present, this problem is made more difficult than necessary by using Prolog (or any other real programming language) as the notation for defining the semantics. Something simpler is needed.

# A Natural Semantics

There is a formal notation that can capture the same basic proof rules used in the val1 predicate, without resorting to Prolog. The semantics for Language One should define a relation between ASTs and their results when evaluated. Let’s use the symbol → to represent this relation, writing E → v to mean that the evaluation of the AST E produces the final value v. So, for example, the semantics should conclude that times (const (2) , const (3)) →6.

This → relation can be defined by giving a collection of rules. The rules are a bit like Prolog rules, but written using a different notation. For example, here is the rule for times nodes in the AST:

```
E₁→v₁   E₂→v₂
-------------------
times(E₁,E₂)→v₁×v₂
```

Above the line are the conditions; below the line is the conclusion. This rule can be read as saying that if the evaluation of E₁ produces the final value v₁, and if the evaluation of E₂ produces the final value v₂, then the evaluation of times(E₁,E₂) produces the final value v₁ × v₂. Here are all the rules defining the → relation for Language One, side by side with the corresponding clauses for the val1 predicate:

```
E₁→v₁   E₂→v₂          val1 plus (X, Y), Value) :-
-------------------      val1 (X, XValue),
plus(E₁,E₂)→v₁+v₂        val1 (Y, YValue),
                         Value is XValue + YValue.
```