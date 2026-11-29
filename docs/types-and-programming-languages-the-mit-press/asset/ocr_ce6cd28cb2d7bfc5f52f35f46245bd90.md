| R(∀Y<:S.T) = | { ∀Y<:S. R(T) if X ∉ FV(S) Top if X ∈ FV(S) } | L(∀Y<:S.T) = | { ∀Y<:S. L(T) if L(T) ≠ fail and X ∉ FV(S) fail otherwise } |
| --- | --- | --- | --- |
| R({∃Y<:S.T}) = | { {∃Y<:S. R(T)} if X ∉ FV(S) Top if X ∈ FV(S) } | L({∃Y<:S.T}) = | { {∃Y<:S. L(T)} if L(T) ≠ fail and X ∉ FV(S) fail otherwise } |
| R(S→T) = | { L(S) → R(T) if L(S) ≠ fail Top if L(S) = fail } | L(S→T) = | { fail if L(T) = fail if L(T) = fail } |
| R(X) = | T where X<:T ∈ Γ | L(X) = | fail |
| R(Y) = | Y when Y ≠ X | L(Y) = | Y when Y ≠ X |
| R(Top) = | Top | L(Top) = | Top |

Figure A-2: Minimal X-free supertype and maximal X-free subtype of a given type

that, when applied to a type T, yields the proper type T–T of functions from T to T.

In other words, ∀X.X→X is a type whose elements are term-level functions from types to terms; instantiating one of these (by applying it to a type, written τ [T]) yields an element of the arrow type T→T. On the other hand, λX.X→X is itself a function (from types to types); instantiating it with a type T (written (λX.X→X) T) yields the type T→T itself, not one of its elements.

For example, if fn has type ∀X.X→X and op = λX.X→X, then fn [T] : T→T = Op T.

+   29.1.2 SOLUTION: Nat = Nat is a (proper) type of functions, not a function at the level of types.

+   30.3 SOLUTION: Lemma 30.3.1 is used in the T-ABS, T-TAPP, and T-EQ cases. Lemma 30.3.2 is used in the T-VAR case.

+   30.3.8 SOLUTION: By induction on the total sizes of the given derivations, with a case analysis on the final rules of both. If either derivation ends with QR-REFL, then the other derivation is the desired result. If either derivation ends with QR-ABS, QR-ARROW, or QR-ALL, then by the form of the rules, both derivations must end with the same rule, and the result follows by straightforward