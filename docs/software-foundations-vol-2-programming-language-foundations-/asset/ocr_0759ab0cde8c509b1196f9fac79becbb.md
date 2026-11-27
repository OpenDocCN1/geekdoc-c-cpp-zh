where "Q [ X > a ]" is pronounced "Q where a is substituted for X".

For example, these are valid applications of the assignment rule:

```
```
{{ (X <= 5) [X > X + 1]
  i.e., X + 1 <= 5 }}
X ::= X + 1
{{ X <= 5 }}
```
```

```
```
{{ (X = 3) [X > 3]
  i.e., 3 = 3 }}
X ::= 3
{{ X = 3 }}
```
```

```
```
{{ (0 <= X /\ X <= 5) [X > 3]
  i.e., (0 <= 3 /\ 3 <= 5) }}
X ::= 3
{{ 0 <= X /\ X <= 5 }}
```
```

To formalize the rule, we must first formalize the idea of "substituting an expression for an Imp variable in an assertion", which we refer to as assertion substitution, or assn_sub. That is, given a proposition P, a variable X, and an arithmetic expression a, we want to derive another proposition P' that is just the same as P except that P' should mention a wherever P mentions X.

Since P is an arbitrary Coq assertion, we can't directly "edit" its text. However, we can achieve the same effect by evaluating P in an updated state:

```
```
Definition assn_sub X a P : Assertion :=
  fun (st : state) =>
    P (X !-> aeval st a ; st).
```
```

```
```
Notation "P [ X > a ]" := (assn_sub X a P)
  (at level 10, X at next level).
```
```

That is, P [ X > a ] stands for an assertion — let's call it P' — that is just like P except that, wherever P looks up the variable X in the current state, P' instead uses the value of the expression a.

To see how this works, let's calculate what happens with a couple of examples. First, suppose P' is (X <= 5) [X > 3] — that is, more formally, P' is the Coq expression

```
```
fun st =>
  (fun st' => st' X <= 5)
  (X !-> aeval st 3 ; st),
```
```

which simplifies to

```
```
fun st =>
  (fun st' => st' X <= 5)
```
```