Proof: Exercise. The proof is actually so direct that there is almost nothing to say; but writing out some of the details is good practice in "setting up" proofs about the typing relation.

For many of the type systems that we will see later in the book, this simple correspondence between terms and derivations will not hold: a single term will be assigned many types, and each of these will be justified by many typing derivations. In these systems, there will often be significant work involved in showing that typing derivations can be recovered effectively from terms.

Next, a canonical forms lemma tells us the possible shapes of values of various types.

# 9.3.4 LEMMA [CANONICAL FORMS]:

+   1. If v is a value of type Bool, then v is either true or false.

+   2. If v is a value of type T1 -> T2, then v = \lambda x:T1 . t2.

Proof: Straightforward. (Similar to the proof of the canonical forms lemma for arithmetic expressions, 8.3.1.)

Using the canonical forms lemma, we can prove a progress theorem analogous to Theorem 8.3.2. The statement of the theorem needs one small change: we are interested only in _closed_ terms, with no free variables. For open terms, the progress theorem actually fails: a term like `f true` is a normal form, but not a value. However, this failure does not represent a defect in the language, since complete programs—which are the terms we actually care about evaluating—are always closed.

# 9.3.5 THEOREM [PROGRESS]: Suppose t is a closed, well-typed term (that is, |- t : T for some T). Then either t is a value or else there is some t' with t -> t'.

Proof: Straightforward induction on typing derivations. The cases for boolean constants and conditions are exactly the same as in the proof of progress for typed arithmetic expressions (8.3.2). The variable case cannot occur (because t is closed). The abstraction case is immediate, since abstractions are values. The only interesting case is the one for application, where t = t1 t2 with |- t1 : T11 -> T12 and |- t2 : T11. By the induction hypothesis, either t1 is a value or else it can make a step of evaluation, and likewise t2. If t1 can take a step, then rule E-APP1 applies to t. If t1 is a value and t2 can take a step, then rule E-APP2 applies. Finally, if both t1 and t2 are values, then the canonical forms lemma tells us that t1 has the form \lambda x:T11 . t12, and so rule E-APPABS applies to t.