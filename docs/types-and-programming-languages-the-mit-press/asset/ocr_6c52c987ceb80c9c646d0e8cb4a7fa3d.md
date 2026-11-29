# 8.3.1 LEMMA [CANONICAL FORMS]: 1. If v is a value of type Bool, then v is either true or false.

+   2. If v is a value of type Nat, then v is a numeric value according to the grammar in Figure 3-2.

Proof: For part (1), according to the grammar in Figures 3-1 and 3-2, in this language can have four forms: true, false, 0, and succ nv, where nv is a numeric value. The first two cases give us the desired result immediately. The last two cannot occur, since we assumed that v has type Bool and cases 4 and 5 of the inversion lemma tell us that 0 and succ nv can have only type Nat, not Bool. Part (2) is similar.

# 8.3.2 THEOREM [PROGRESS]: Suppose t is a well-typed term (that is, t : T for some T). Then either t is a value or else there is some t' with t -> t'.

Proof: By induction on a derivation of t : T. The T-TRUE, T-FALSE, and T-ZERO cases are immediate, since t in these cases is a value. For the other cases, we argue as follows.

Case T-IF: t = if t1 then t2 else t3 t1 : Bool t2 : T t3 : T By the induction hypothesis, either t1 is a value or else there is some t1' such that t1 -> t1'. If t1 is a value, then the canonical forms lemma (8.3.1) assures us that it must be either true or false, in which case either E-IFTRUE or E-IFFALSE applies to t. On the other hand, if t1 -> t1', then, by T-IF, t -> if t1' then t2 else t3.

Case T-SUCC: t = succ t1 t1 : Nat By the induction hypothesis, either t1 is a value or else there is some t1' such that t1 -> t1'. If t1 is a value, then, by the canonical forms lemma, it must be a numeric value, in which case so is t. On the other hand, if t1 -> t1', then, by E-SUCC, succ t1 -> succ t1'.

Case T-PRED: t = pred t1 t1 : Nat By the induction hypothesis, either t1 is a value or else there is some t1' such that t1 -> t1'. If t1 is a value, then, by the canonical forms lemma, it must be a numeric value, i.e., either 0 or succ nv1 for some nv1, and one of the rules E-PREDZERO or E-PREDSUCC applies to t. On the other hand, if t1 -> t1', then, by E-PRED, pred t1 -> pred t1'.

Case T-ISZERO: t = iszero t1 t1 : Nat Similar.

The proof that types are preserved by evaluation is also quite straightforward for this system.