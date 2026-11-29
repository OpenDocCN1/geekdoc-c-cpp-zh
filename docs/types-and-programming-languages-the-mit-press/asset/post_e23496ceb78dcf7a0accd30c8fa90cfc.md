
recursive type—i.e., using the standard notation for substitution, it is [X -> (mu X.T)]T. For example, the type NatList, i.e.,

```
mu X.<nil:Unit, cons:{Nat,X}>,

```

unfolds to

```
<nil:Unit, cons:{Nat, mu X.<nil:Unit, cons:{Nat,X}>>>.

```

In a system with iso-recursive types, we introduce, for each recursive type mu X.T, a pair of functions

```
unfold[mu X.T] : mu X.T -> [X -> mu X.T]T
fold[mu X.T] : [X -> mu X.T]T -> mu X.T

```

that “witness the isomorphism” by mapping values back and forth between the two types:

![](img/98337557cb307c5c7d8819675d41a501_300_0.png)

The fold and unfold maps are provided as primitives by the language, as described in Figure 20.1. The fact that they form an isomorphism is captured by the evaluation rule E-UNFLDFLD, which annihilates a fold when it meets a corresponding unfold. (The evaluation rule does not require the type annotations on the fold and the unfold to be the same, since we would have to invoke the typechecker at run time to verify such a constraint. However, in the evaluation of a well-typed program, these two type annotations will be equal whenever E-UNFLDFLD is applied.)

Both approaches are widely used in both theoretical studies and programming language designs. The equi-recursive style is arguably more intuitive, but places stronger demands on the typechecker, which must effectively infer the points where fold and unfold annotations should occur. Moreover, the interactions between equi-recursive types and other advanced typing features such as bounded quantification and type operators can be quite complex, leading to significant theoretical difficulties (e.g. Ghelli, 1993; Colazzo and Ghelli, 1999) or even undecidable typechecking problems (Solomon, 1978).

The iso-recursive style is notationally somewhat heavier, requiring programs to be decorated with fold and unfold instructions wherever recursive types are used. In practice, however, these annotations can often be "hidden" by coalescing them with other annotations. In languages in the ML family, for example, every datatype definition implicitly introduces a recursive type. Each use of one of the constructors to build a value of the datatype implicitly includes a fold, and each constructor appearing in a pattern match implicitly forces an unfold. Similarly, in Java each class definition implicitly introduces a recursive type, and invoking a method on an object involves an implicit unfold. This felicitous overlap of mechanisms makes the iso-recursive style quite palatable in practice.

For example, here is the NatList example in iso-recursive form. First, it is convenient to define an abbreviation for the unfolded form of NatList:

```
NLBody = <nil:Unit, cons:{Nat,NatList}>;
```

Now, nil is defined by building a variant, of type NLBody, and then folding it up as a NatList; cons is similar.

```
nil = fold [NatList] <nil=unit> as NLBody;
cons = λn:Nat. \l:NatList. fold [NatList] <cons={n,l}> as NLBody;
```

Conversely, the definitions of the isnil, hd, and tl operations need to take a NatList and consider it as a variant so that they can perform a case analysis on its tag. This is achieved by unfolding the argument l:

```
isnil = \l:NatList.
case unfold [NatList] l of
<nil> => true
| <cons> => false;
hd = \l:NatList.
case unfold [NatList] l of
<nil> => 0
| <cons> => p.1;
tl = \l:NatList.
case unfold [NatList] l of
<nil> => l
| <cons> => p.2;
```

- 20.2.1 EXERCISE [RECOMMENDED, **]: Reformulate some of the other examples in §20.1 (in particular, the fixT example on page 273) with explicit fold and unfold annotations. Check them using the fullisorec checker.

- 20.2.2 EXERCISE [** -->]: Sketch proofs of the progress and preservation theorems for the iso-recursive system.

## 20.3 Subtyping

The final question that we need to address in this chapter concerns the combination of recursive types with the other major refinement of the simply typed lambda-calculus that we have seen so far—subtyping. For example, supposing that the type Even is a subtype of Nat, what should be the relation between the types \(\mu X.\text{Nat} \dashv (\text{Even} \times X)\) and \(\mu X.\text{Even} \dashv (\text{Nat} \times X)\)?

The simplest way to think through such questions is to view them “in the limit”—i.e., using an equi-recursive treatment of recursive types. In the present example, the elements inhabiting both types can be thought of as simple reactive processes (cf. page 271): given a number, they can return another number plus a new process that is ready to receive a number, and so on. Processes belonging to the first type always yield even numbers and are capable of accepting arbitrary numbers. Those belonging to the second type yield arbitrary numbers, but expect always to be given even numbers. The constraints both on what arguments the function must accept and on what results it may return are more demanding for the first type, so intuitively we expect the first to be a subtype of the second. We can draw a picture summarizing these calculations as follows:

![](img/98337557cb307c5c7d8819675d41a501_302_0.png)

Can this intuitive argument be made precise? Indeed it can, as we shall see in Chapter 21.

## 20.4 Notes

Recursive types in computer science go back at least to Morris (1968). Basic syntactic and semantic properties (without subtyping) are collected in Cardone and Coppo (1991). Properties of infinite and regular trees are surveyed by Courcelle (1983). Basic syntactic and semantic properties of recursive types without subtyping were established in early papers by Huet (1976) and MacQueen, Plotkin, and Sethi (1986). The relation between iso- and equi-recursive systems was explored by Abadi and Fiore (1996). Additional citations on recursive types with subtyping can be found in §21.12.

Morris (1968, pp. 122–124) first observed that recursive types can be used to construct a well-typed Fix operator for terms (§20.1).

The two formulations of recursive types have been around since the earliest work in the area, but the pleasantly mnemonic terms iso-recursive and equi-recursive are a recent coinage by Crary, Harper, and Puri (1999).

## 21 Metatheory of Recursive Types

In Chapter 20 we saw two alternative presentations of recursive types: equi-recursive types, which are definitionally equivalent to their unfoldings, and iso-recursive types, where this equivalence is explicitly witnessed by fold and unfold terms. In this chapter, we develop the theoretical foundations of typecheckers for equi-recursive types. (Implementing iso-recursive types is comparatively straightforward.) We will deal with a system including both recursive types and subtyping, since these are often combined in practice. A system with equi-recursive types but not subtyping would be only a little simpler, since we would still need to check equivalence of recursive types.

We saw in Chapter 20 that subtyping for equi-recursive types can be understood intuitively in terms of infinite subtyping derivations over infinite types. Our job here is to make these intuitions precise using the mathematical framework of coinduction, and to draw a precise connection between infinite trees and derivations and the finite representations manipulated by an actual subtyping algorithm.

We begin in §21.1 by reviewing the basic theory of inductive and coinductive definitions and their associated proof principles. §21.2 and §21.3 instantiate this general theory for the case of subtyping, defining both the familiar inductive subtype relation on finite types and its coinductive extension to infinite types. §21.4 makes a brief detour to consider some issues connected with the rule of transitivity (a notorious troublemaker in subtyping systems, as we have seen). §21.5 derives simple algorithms for checking membership in inductively and co-inductively defined sets; §21.6 considers more refined algorithms. These algorithms are applied to subtyping for the important special case of “regular” infinite types in §21.7. §21.8 introduces μ-types as a finite notation for representing infinite types and proves that the more complex (but finitely implementable) subtype relation on μ-types corresponds to

The system studied in this chapter is the simply typed calculus with subtyping (Figure 15-1), products (11-5), and equi-recursive types. The corresponding checker is equirec.
