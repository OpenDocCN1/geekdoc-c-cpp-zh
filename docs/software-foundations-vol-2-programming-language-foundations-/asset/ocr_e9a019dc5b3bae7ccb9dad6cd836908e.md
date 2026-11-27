However, when an assumption is a conjunction, auto and eauto are not able to exploit this conjunction. It can be quite surprising at first that eauto can prove very complex goals but that it fails to prove that F /\ F' implies F. The tactics iauto and jauto are able to decompose conjunctions from the context. Here is an example.

```
```coq
Lemma solving_conj_hyp : (F F' : Prop),
  F /\ F' ->
  F.
Proof. auto. eauto. jauto. (* or iauto *) Qed.
```
```

The tactic jauto is implemented by first calling a pre-processing tactic called jauto_set, and then calling eauto. So, to understand how jauto works, one can directly call the tactic jauto_set.

```
```coq
Lemma solving_conj_hyp' : (F F' : Prop),
  F /\ F' ->
  F.
Proof. intros. jauto_set. eauto. Qed.
```
```

Next is a more involved goal that can be solved by iauto and jauto.

```
```coq
Lemma solving_conj_more : (P Q R : nat->Prop) (F : Prop),
  (F -> (n m, (Q m /\ R n) -> P n)) ->
  (F -> R 2) ->
  Q 1 ->
  P 2.
Proof. jauto. (* or iauto *) Qed.
```
```

The strategy of iauto and jauto is to run a global analysis of the top-level conjunctions, and then call eauto. For this reason, those tactics are not good at dealing with conjunctions that occur as the conclusion of some universally quantified hypothesis. The following example illustrates a general weakness of Coq proof search mechanisms.

```
```coq
Lemma solving_conj_hyp_forall : (P Q : nat->Prop),
  ( n, P n /\ Q n) ->
  P 2.
Proof.
auto. eauto. iauto. jauto.
(* Nothing works, so we have to do some of the work by hand *)
intros. destruct (H 2). auto.
Qed.
```
```

This situation is slightly disappointing, since automation is able to prove the following goal, which is very similar. The only difference is that the universal quantification has been distributed over the conjunction.

```
```coq
Lemma solved_by_jauto : (P Q : nat->Prop) (F : Prop),
  (n, P n) (n, Q n) ->
  P 2.
Proof. jauto. (* or iauto *) Qed.
```
```