```
E₁→v₁  E₂→v₂
----------------
times(E₁,E₂)→v₁ × v₂
val1 (times (X, Y, Value) :-
val1 (X, XValue),
val1 (Y, YValue),
Value is XValue * YValue.

const(n)→eval(n)
val1 (const (X), X) .
```

These three rules form a natural semantics for Language One. Notice that the natural semantics still needs low-level definitions for operations. Those functions +, x, and eval still have to be specified in detail, although those specifications are not given here. Notice also that the natural semantics still has a meta-definition problem. It is not hard to see, informally, how a set of rules like the one above defines a → relation, but defining that connection formally requires a bit more mathematics than will be ventured here. Take the author's word for it, however: it is vastly simpler than giving a formal semantics for Prolog!

A natural semantics may have more than one rule for an AST node—something you will need to know if you try Exercise 2. For a language with an ML-style if-then-else expression, the natural semantics might have rules like this:

```
E₁→true  E₂→v₂
-------------------
if(E₁,E₂,E₃)→v₂

E₁→false E₃→v₃
-------------------
if(E₁,E₂,E₃)→v₃
```

In this case, of course, at most one of these rules can apply to a given AST node. In general, it may be necessary to prove that the language defined is deterministic—that there is no program for which the → relation defines more than one possible final value. In Prolog terms, this would be like proving that for every AST P there is no more than one X for which val1 (P, X).

# 23.3 Language Two—Adding Variables

Now Language One will be extended by the addition of variables, along with an ML-style let expression for defining them. Some new tokens will be added: vari-