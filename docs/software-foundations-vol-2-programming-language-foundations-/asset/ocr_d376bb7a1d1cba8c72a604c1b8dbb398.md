assumption that auto could apply. In general, auto can have several choices at every step. The strategy of auto consists of trying all of the possibilities (using a depth-first search exploration).

To illustrate how automation works, we are going to extend the previous example with an additional assumption asserting that P k is also derivable from P (k +1). Adding this hypothesis offers a new possibility that auto could consider at every step.

There exists a special command that one can use for tracing all the steps that proof-search considers. To view such a trace, one should write debug eauto. (For some reason, the command debug auto does not exist, so we have to use the command debug eauto instead.)

```
Lemma working_of_auto_1 : (P : nat->Prop),
  (* Hypothesis H1: * ) (P 0) ->
  (* Hypothesis H2: * ) (k, P (k+1) -> P k) ->
  (* Hypothesis H3: * ) (k, P (k+1) -> P k) ->
  (* Goal: * ) (P 2).
(* Uncomment "debug" in the following line to see the debug trace: *)
Proof. intros P H1 H2 H3. (* debug *) eauto. Qed.
```

The output message produced by debug eauto is as follows.

```
1 depth=5
1.1 depth=4 simple apply H2
1.1.1 depth=3 simple apply H2
1.1.1.1 depth=3 exact H1
```

The depth indicates the value of n with which eauto n is called. The tactics shown in the message indicate that the first thing that eauto has tried to do is to apply H2. The effect of applying H2 is to replace the goal P 2 with the goal P 1. Then, again, H2 has been applied, changing the goal P 1 into P 0. At that point, the goal was exactly the hypothesis H1.

It seems that eauto was quite lucky there, as it never even tried to use the hypothesis H3 at any time. The reason is that auto always tried to use the H2 first. So, let's permute the hypotheses H2 and H3 and see what happens.

```
Lemma working_of_auto_2 : (P : nat->Prop),
  (* Hypothesis H1: * ) (P 0) ->
  (* Hypothesis H2: * ) (k, P (k+1) -> P k) ->
  (* Hypothesis H2: * ) (k, P (k-1) -> P k) ->
  (* Goal: * ) (P 2).
Proof. intros P H1 H3 H2. (* debug *) eauto. Qed.
```

This time, the output message suggests that the proof search investigates many possibilities. If we print the proof term:

```
Print working_of_auto_2.
```

we observe that the proof term refers to H3. Thus the proof is not the simplest one, since only H2