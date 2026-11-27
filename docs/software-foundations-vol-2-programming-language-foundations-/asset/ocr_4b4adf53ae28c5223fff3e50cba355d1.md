the overall final partial state is (X, 3). To compensate for forgetting that Y is 4, we need to add an assignment Y := 4 to the end of the THEN branch. So, the residual program will be something like

```
SKIP;
TEST Y <= 4 THEN
  SKIP;
  SKIP;
  Y := 4
ELSE SKIP FI
```

Programming this case in Coq calls for several auxiliary functions: we need to compute the intersection of two pe_states and turn their difference into sequences of assignments.

First, we show how to compute whether two pe_states to disagree at a given variable. In the theorem pe_disagree_domain, we prove that two pe_states can only disagree at variables that appear in at least one of them.

```
Definition pe_disagree_at (pe_st1 pe_st2 : pe_state) (V:string) :
bool :=
  match pe_lookup pe_st1 V, pe_lookup pe_st2 V with
  | Some x, Some y => negb (x =? y)
  | None, None => false
  | _, _ => true
  end.
```

Theorem pe_disagree_domain: (pe_st1 pe_st2 : pe_state) (V:string),
true = pe_disagree_at pe_st1 pe_st2 V ->
In V (map (λfst _) pe_st1 ++ map (λfst _) pe_st2).

Proof. unfold pe_disagree_at. intros pe_st1 pe_st2 V H.
apply in_app_iff.
remember (pe_lookup pe_st1 V) as lookup1.
destruct lookup1 as [n1|]. left. apply pe_domain with n1. auto.
remember (pe_lookup pe_st2 V) as lookup2.
destruct lookup2 as [n2|]. right. apply pe_domain with n2. auto.
inversion H. Qed.

We define the pe_compare function to list the variables where two given pe_states disagree. This list is exact, according to the theorem pe_compare_correct: a variable appears on the list if and only if the two given pe_states disagree at that variable. Furthermore, we use the pe_unique function to eliminate duplicates from the list.

```
Fixpoint pe_unique (l : list string) : list string :=
  match l with
  | [] => []
  | x :: l =>
    x :: filter (fun y => if eqb_string x y then false else true)
    (pe_unique l)
  end.
```

Theorem pe_unique_correct: l x,
In x l -> In x (pe_unique l).