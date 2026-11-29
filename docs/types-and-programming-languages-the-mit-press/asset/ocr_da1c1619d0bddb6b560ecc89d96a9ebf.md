and T2 is a positive (negative) occurrence. If ∀X:<:T1 . T2 is a positive (respectively, negative) occurrence, then T1 is a negative (resp. positive) occurrence and T2 is a positive (negative) occurrence. The positive and negative occurrences in a subtyping statement Γ ⊢ S <: T are defined as follows: the type S and the bounds of type variables in Γ are negative occurrences. The type T is a positive occurrence.

The words "positive" and "negative" come from logic. According to the well-known Curry-Howard correspondence between propositions and types (§9.4), the type S → T corresponds to the logical proposition S ⇒ T, which, by the definition of logical implication, is equivalent to ¬S ∨ T. The subposition S here is obviously in a "negative" position—that is, inside of an odd number of negations—and if only the whole implication appears inside an even number of negations. Note that a positive occurrence in T corresponds to a negative occurrence in ¬T.

# 28.5.4. FACT: If X occurs only positively in S and negatively in T, then X:<:U ⊢ S <: T iff ⊢ [X → U]S <: [X → U]T.

Proof: EXERCISE [** * -].

Now, let T be the following type

```
T = VX0:<:Top. VX1:<:Top. VX2:<:Top.
~(VY0:<:X0. VY1:<:X1. VY2:<:X2. ~X0)
```

and consider the subtyping statement

```
|- T <: VX0:<:T. VX1:<:P. VX2:<:Q.
~(VY0:<:Top. VY1:<:Top. VY2:<:Top,
~(VZ0:<:Y0. VZ1:<:Y1. VZ2:<:Y1. U)).
```

We can think of this statement as a description of the state of a simple computer. The variables X1 and X2 are the "registers" of this machine. Their current contents are the types P and Q. The "instruction stream" of the machine is the third line: the first instruction is encoded in the bounds (Y2 and Y1— note their order) of the variables Z1 and Z2, and the unspecified type U is the remaining instructions in the program. The type T, the nested negations, and the bound variables X0 and Y0 here play much the same role as their counterparts in the simpler example above: they allow us to "turn the crank" and get back to a subgoal of the same shape as the original goal. One turn of the crank will correspond to one cycle of our machine.

In this example, the instruction at the front of the instruction stream encodes the command "switch the contents of registers 1 and 2." To see this,