
PairNat = ∀X. (CNat→CNat→X) → X;

can be used to represent pairs of numbers, by writing functions

```
pairNat : CNat→CNat→PairNat;
fstNat : PairNat→CNat;
sndNat : PairNat→CNat;
```

for constructing elements of this type from pairs of numbers and for accessing their first and second components.

### 23.4.9 EXERCISE [Recommended, ***]: Use the functions defined in Exercise 23.4.8 to write a function pred that computes the predecessor of a Church numeral (returning 0 if its input is 0). Hint: the key idea is developed in the example in §5.2. Define a function f : PairNat→PairNat that maps the pair (i,j) into (i + 1,i)—that is, it throws away the second component of its argument, copies the first component to the second, and increments the first. Then n applications of f to the starting pair (0,0) yields the pair (n,n − 1), from which we extract the predecessor of n by projecting the second component.

### 23.4.10 EXERCISE [***]: There is another way of computing the predecessor function on Church numerals. Let k stand for the untyped lambda-term λx. λy. x and i for λx. x. The untyped lambda-term

```
vpred = λn. λs. λz. n (λp. λq. q (p s)) (k z) i
```

(from Barendregt, 1992, who attributes it to J. Velmans) computes the predecessor of an untyped Church numeral. Show that this term can be typed in System F by adding type abstractions and applications as necessary and annotating the bound variables in the untyped term with appropriate types. For extra credit, explain why it works!

## Encoding Lists

As a final example, let us extend the Church encodings of numbers to lists. This is a nice demonstration of the expressive power of pure System F, since it shows that all of the programming examples in the subsection above on polymorphic list manipulation can actually be expressed in the pure language. (For convenience, we do use the fix construct for defining general recursive functions, but essentially the same constructions can be carried out without it. See Exercises 23.4.11 and 23.4.12.)

We saw in Exercise 5.2.8 that lists can be encoded in the untyped lambda-calculus in a fashion quite similar to the encoding of natural numbers. In effect, a number in unary notation is like a list of dummy elements. Generalizing this idea to elements of any type, we arrive at a Church encoding for lists, where a list with elements x, y, and z is represented as a function that, given any function f and starting value v, calculates f x (f y (f z v)). In OCaml terminology, a list is represented as its own fold_right function. The type List X of lists with elements of type X is defined as follows:

```
List X = ∀R. (X→R→R) → R → R;
```

The nil value for this representation of lists easy to write.¹

```
nil = ∀X. (∀R. ∀c:X→R→R. ∀n:R. n) as List X;
```

- nil : ∀X. List X

The cons and isnil operations are also easy:

```
cons = ∀X. ∀hd:X. ∀tl:List X. (∀R. ∀c:X→R→R. ∀n:R. c hd (tl [R] c n)) as List X;
```

- cons : ∀X. X → List X → List X

```
isnil = ∀X. ∀l:List X. l [Bool] (∀hd:X. ∀tl:Bool. false) true;
```

- isnil : ∀X. List X → Bool

For the head operation, we need to work a little harder. The first difficulty is what to do about head of the empty list. We can address this by recalling that, if we have a general fixed point operator in the language, we can use it to construct an expression of any type. In fact, using type abstraction, we can go further and write a single, uniform function that, given a type X, yields a function from Unit to X that diverges when applied to unit.

```
diverge = ∀X. ∀_:Unit. fix (∀x:X. x);
```

- diverge : ∀X. Unit → X

Now we can use diverge [X] unit as the “result” of head [X] nil.

```
head = ∀X. ∀l:List X. l [X] (∀hd:X. ∀tl:X. hd) (diverge [X] unit);
```

- head : ∀X. List X → X

Unfortunately, this definition is not yet quite what we want: it will always diverge, even when applied to non-empty lists. To get the right behavior, we need to reorganize a little so that diverge[X] is not actually passed its Unit argument when it is supplied as an argument to l. This is accomplished by moving the unit argument and changing the type of the first argument to l correspondingly:

1. The as annotation here helps the typechecker print the type of nil in a readable form. As we saw in §11.4, all the typecheckers used in this book perform a simple abbreviation-collapsing step before printing types, but the collapsing function is not smart enough to deal automatically with “parametric abbreviations” like List.

```
head =
ΛX. λl:List X.
(l [Unit→X] (λhd:X. λtl:Unit→X. λ_:Unit. hd) (diverge [X]))
unit;
```

- head : ∀X. List X → X

That is, l is applied to a function of type X→(Unit→X)→(Unit→X) and a base value of type Unit→X, and it constructs a function of type Unit→X. In the case where l represents the empty list, this result will be diverge[X]; but in the case where l represents a non-empty list, the result will be a function that takes unit and returns the head element of l. The result from l is applied to unit at the end to get the actual head element (or, if we are unlucky, diverge), so that head has the type we expect.

For the tail function, we use the abbreviation Pair X Y (generalizing the PairNat type from Exercise 23.4.8) for the Church encoding of pairs with first component of type X and second component of type Y:

```
Pair X Y = ∀R. (X→Y→R) → R;
```

The operations on pairs are simple generalizations of the operations on the type PairNat above:

- pair : ∀X. ∀Y. X → Y → Pair X Y
- fst : ∀X. ∀Y. Pair X Y → X
- snd : ∀X. ∀Y. Pair X Y → Y

Now the tail function can be written like this:

```
tail =
ΛX. λl:List X.
(fst [List X] [List X] (
l [Pair (List X) (List X)]
(λhd:X. λtl:Pair (List X) (List X).
pair [List X] [List X]
(snd [List X] [List X] tl)
(cons [X] hd (snd [List X] [List X] tl))))
(pair [List X] [List X] [nil] [nil] X))));
```

- tail : ∀X. List X → List X

### 23.4.11 EXERCISE [**]: Strictly speaking, the examples in this subsection have not been expressed in pure System F, since we used the fix operator to construct a value to be "returned" when head is applied to an empty list. Write an alternative version of head that takes an extra parameter to be returned (instead of diverging) when the list is empty.

### 23.4.12 EXERCISE [RECOMMENDED, ***]: In pure System F (without fix), write a function insert of type

```
∀X. (X→X→Bool) → List X → X → List X
```

that takes a comparison function, a sorted list, and a new element, and inserts the element into the list at the appropriate point (i.e., after all the elements smaller than it). Next, use insert to build a sorting function for lists in pure System F.

## 23.5 Basic Properties

The fundamental properties of System F are very similar to those of the simply typed lambda-calculus. In particular, the proofs of type preservation and progress are straightforward extensions of the ones we saw in Chapter 9.

### 23.5.1 THEOREM [PRESERVATION]: If Γ ⊢ t : T and t → t', then Γ ⊢ t' : T.

Proof: EXERCISE [RECOMMENDED, ***].

### 23.5.2 THEOREM [PROGRESS]: If t is a closed, well-typed term, then either t is a value or else there is some t' with t → t'.

Proof: EXERCISE [RECOMMENDED, ***].

System F also shares with λ-calculus the property of normalization—the fact that the evaluation of every well-typed program terminates.² Unlike the type safety theorems above, normalization is quite difficult to prove (indeed, it is somewhat astonishing that it holds at all, considering that we can code things like sorting functions in the pure language, as we did in Exercise 23.4.12, without resorting to fix). This proof, based on a generalization of the method presented in Chapter 12, was a major achievement of Girard's doctoral thesis (1972; also see Girard, Lafont, and Taylor, 1989). Since then, his proof technique has been analyzed and reworked by many others; see Gallier (1990).

### 23.5.3 THEOREM [NORMALIZATION]: Well-typed System F terms are normalizing.

2. Indeed, presentations of System F with more permissive operational semantics based on full beta-reduction have the strong normalization property: every reduction path starting from a well-typed term is guaranteed to terminate.
