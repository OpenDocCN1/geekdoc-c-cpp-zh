
```
| ltac_wild
  first [ let U := boxerlist_next_type vs' in
    match U with
    | ltac_wild
      match T with
      | ?P -> ?Q first [ app_assert t P cont' | fail 3 ]
        | _:?A, _ first [ app_typeclass t cont',
          | app_evar t A cont',
          | fail 3 ]
      end
      | _ match T with (* should test T for unifiability *)
        | U -> ?Q first [ app_assert t U cont' | fail 3 ]
        | _:U, _ first
          | app_typeclass t cont'
          | app_evar t U cont'
          | fail 3 ]
        | ?P -> ?Q first [ app_assert t P cont | fail 3 ]
        | _:?A, _ first
          | app_typeclass t cont
          | app_evar t A cont
          | fail 3 ]
      end
      | fail 2 ]
    | _ match T with
      | ?P -> ?Q first [ app_arg t P v cont'
        | app_assert t P cont
        | fail 3 ]
      | _:Type, _ match type of v with
        | Type first [ cont' (t v)
          | app_evar t Type cont
          | fail 3 ]
        | _ first [ app_evar t Type cont
          | fail 3 ]
      end
      | _:?A, _ let V := type of v in
        match type of V with
        | Prop first [ app_typeclass t cont
          | app_evar t A cont
          | fail 3 ]
        | _ first [ cont' (t v)
          | app_typeclass t cont
          | app_evar t A cont
          | fail 3 ]
        end
      end
    end
    end in
    go t vs.
    (* --TODO: use local function for first ... *)
    (* --old version
```

```
Ltac build_app_hnts t vs final :=
  let rec go t vs :=
    match vs with
    | nil => first
      | fail 1
      | (boxer ltac_wilds):_ =>> first build_app_alls t final | fail 1
      | (boxer ?v):?vs' =>>
        let cont t v := go t vs in
        let cont' t v := go t' vs' in
        let T : type of t in
        let T := eval hnf in T in
        match v with
        | ltac_wild =>
          first let U := boxerlist_next_type vs' in match U with |
          first match T with | ?P -> ?Q first [ app_assert t P cont' |
          fail 3 ] | _:?A, _ first [ app_evar t A cont' | fail 3 ] end | _
          match T with (* should test T for unifiability *) |
          U -> ?Q first [ app_assert t U cont' | fail 3 ] | _:U, _
          first [ app_evar t U cont' | fail 3 ] | ?P -> ?Q first [ app_assert
          t P cont' | fail 3 ] | _:?A, _ first [ app_evar t A cont | fail 3
          ] end end | fail 2 |
        _ =>>
          match T with
          | ?P -> ?Q =>> first app_arg t P v cont' | app_assert t P
          cont | fail 3 |
          forall _:?A, _ =>> first cont' (t v) | app_evar t A cont |
          fail 3
          end
        end in
      go t vs.
*)
```

```
Ltac build_app_args final :=
  first [
    match args with (@boxer ?T ?t)::?vs
    let t := constr:(t:T) in
    build_app_hnts t vs final;
    fast_rm_inside args
    end
    | fail 1 "Instantiation fails for:" args].
```

```
Ltac unfold_head_until_product T :=
  eval hnf in T.
```

```
Ltac args_unfold_head_if_not_product args :=
  match args with (@boxer ?T ?t)::?vs
  let T' := unfold_head_until_product T in
  constr:((@boxer T' t)::vs)
  end.
```

```
Ltac args_unfold_head_if_not_product_but_params args :=
  match args with
  | (boxer ?t)::(boxer ?v)::?vs
    args_unfold_head_if_not_product args
  | _ constr:(args)
  end.
```

lets H : (>> E0 E1 .. EN) will instantiate lemma E0 on the arguments Ei (which may be wildcards __), and name H the resulting term. H may be an introduction pattern, or a sequence of introduction patterns I1 I2 IN, or empty. Syntax lets H : E0 E1 .. EN is also available. If the last argument EN is __ (triple-underscore), then all arguments of H will be instantiated.

```
ltac lets_build I Ei :=
  let args := list_boxer_of Ei in
  let args := args_unfold_head_if_not_product_but_params args in
  (* let Ei'' := args_unfold_head_if_not_product Ei'' in*)
  build_app args ltac:(fun R => lets_base I R).
```

```
Tactic Notation "lets" simple_intropattern(I) ":" constr(E) :=
  lets_build I E.
Tactic Notation "lets" ":" constr(E) :=
  let H := fresh in lets H: E.
Tactic Notation "lets" ":" constr(E0)
  constr(A1) :=
  lets: (>> E0 A1).
Tactic Notation "lets" ":" constr(E0)
  constr(A1) constr(A2) :=
  lets: (>> E0 A1 A2).
Tactic Notation "lets" ":" constr(E0)
  constr(A1) constr(A2) constr(A3) :=
  lets: (>> E0 A1 A2 A3).
Tactic Notation "lets" ":" constr(E0)
  constr(A1) constr(A2) constr(A3) constr(A4) :=
  lets: (>> E0 A1 A2 A3 A4).
Tactic Notation "lets" ":" constr(E0)
  constr(A1) constr(A2) constr(A3) constr(A4) constr(A5) :=
  lets: (>> E0 A1 A2 A3 A4 A5).
```

```
(* -- todo: deprecated, do not use *)
Tactic Notation "lets" simple_intropattern(I1) simple_intropattern(I2)
  ":" constr(E) :=
  lets [I1 I2]: E.
Tactic Notation "lets" simple_intropattern(I1) simple_intropattern(I2)
  simple_intropattern(I3) ":" constr(E) :=
  lets [I1 [I2 I3]]: E.
Tactic Notation "lets" simple_intropattern(I1) simple_intropattern(I2)
  simple_intropattern(I3) simple_intropattern(I4) ":" constr(E) :=
  lets [I1 [I2 [I3 I4]]]: E.
Tactic Notation "lets" simple_intropattern(I1) simple_intropattern(I2)
  simple_intropattern(I3) simple_intropattern(I4)
  simple_intropattern(I5) ":" constr(E) :=
  lets [I1 [I2 [I3 [I4 I5]]]]: E.
Tactic Notation "lets" simple_intropattern(I) ":" constr(E0)
  constr(A1) :=
  lets I: (>> E0 A1).
```

```
Tactic Notation "lets" simple_intropattern(I) "::" constr(E0)
  constr(A1) constr(A2) :=
  lets I: (>> E0 A1 A2).
```

```
Tactic Notation "lets" simple_intropattern(I) "::" constr(E0)
  constr(A1) constr(A2) constr(A3) :=
  lets I: (>> E0 A1 A2 A3).
```

```
Tactic Notation "lets" simple_intropattern(I) "::" constr(E0)
  constr(A1) constr(A2) constr(A3) constr(A4) :=
  lets I: (>> E0 A1 A2 A3 A4).
```

```
Tactic Notation "lets" simple_intropattern(I) "::" constr(E0)
  constr(A1) constr(A2) constr(A3) constr(A4) constr(A5) :=
  lets I: (>> E0 A1 A2 A3 A4 A5).
```

```
Tactic Notation "lets" simple_intropattern(I1) simple_intropattern(I2)
"::" constr(E0)
  constr(A1) :=
  lets [I1 I2]: E0 A1.
```

```
Tactic Notation "lets" simple_intropattern(I1) simple_intropattern(I2)
"::" constr(E0)
  constr(A1) constr(A2) :=
  lets [I1 I2]: E0 A1 A2.
```

```
Tactic Notation "lets" simple_intropattern(I1) simple_intropattern(I2)
"::" constr(E0)
  constr(A1) constr(A2) constr(A3) :=
  lets [I1 I2]: E0 A1 A2 A3.
```

```
Tactic Notation "lets" simple_intropattern(I1) simple_intropattern(I2)
"::" constr(E0)
  constr(A1) constr(A2) constr(A3) constr(A4) :=
  lets [I1 I2]: E0 A1 A2 A3 A4.
```

```
Tactic Notation "lets" simple_intropattern(I1) simple_intropattern(I2)
"::" constr(E0)
  constr(A1) constr(A2) constr(A3) constr(A4) constr(A5) :=
  lets [I1 I2]: E0 A1 A2 A3 A4 A5.
```

forwards H: (>> E0 E1 .. EN) is short for forwards H: (>> E0 E1 .. EN ___). The arguments Ei can be wildcards ___ (except E0). H may be an introduction pattern, or a sequence of introduction pattern, or empty. Syntax forwards H: E0 E1 .. EN is also available.

```
Ltac forwards_build_app_arg Ei :=
  let args := list_boxer_of Ei in
  let args := (eval simpl in (args ++ ((boxer ___):nil))) in
  let args := args_unfold_head_if_not_product args in
  args.
```

```
Ltac forwards_then Ei cont :=
  let args := forwards_build_app_arg Ei in
  let args := args_unfold_head_if_not_product_but_params args in
  build_app args cont.
```

```
Tactic Notation "forwards" simple_intropattern(I) ":" constr(Ei) :=
  let args := forwards_build_app_arg Ei in
  lets I: args.
```

```
Tactic Notation "forwards" ":" constr(E) :=
  let H := fresh in forwards H: E.
```

```
Tactic Notation "forwards" ":" constr(E0)
constr(A1) :=
  forwards: (>> E0 A1).
```

```
Tactic Notation "forwards" ":" constr(E0)
constr(A1) constr(A2) :=
  forwards: (>> E0 A1 A2).
```

```
Tactic Notation "forwards" ":" constr(E0)
constr(A1) constr(A2) constr(A3) :=
  forwards: (>> E0 A1 A2 A3).
```

```
Tactic Notation "forwards" ":" constr(E0)
constr(A1) constr(A2) constr(A3) constr(A4) :=
  forwards: (>> E0 A1 A2 A3 A4).
```

```
Tactic Notation "forwards" ":" constr(E0)
constr(A1) constr(A2) constr(A3) constr(A4) constr(A5) :=
  forwards: (>> E0 A1 A2 A3 A4 A5).
```

```
(* --TODO: deprecated, do not use *)
```

```
Tactic Notation "forwards" simple_intropattern(I1)
simple_intropattern(I2)
":" constr(E) :=
  forwards [I1 I2]: E.
```

```
Tactic Notation "forwards" simple_intropattern(I1)
simple_intropattern(I2)
simple_intropattern(I3) ":" constr(E) :=
  forwards [I1 [I2 I3]]: E.
```

```
Tactic Notation "forwards" simple_intropattern(I1)
simple_intropattern(I2)
simple_intropattern(I3) simple_intropattern(I4) ":" constr(E) :=
  forwards [I1 [I2 [I3 I4]]]: E.
```

```
Tactic Notation "forwards" simple_intropattern(I1)
simple_intropattern(I2)
simple_intropattern(I3) simple_intropattern(I4)
simple_intropattern(I5) ":" constr(E) :=
  forwards [I1 [I2 [I3 [I4 I5]]]]: E.
```

```
Tactic Notation "forwards" simple_intropattern(I) ":" constr(E0)
constr(A1) :=
  forwards I: (>> E0 A1).
```

```
Tactic Notation "forwards" simple_intropattern(I) ":" constr(E0)
constr(A1) constr(A2) :=
  forwards I: (>> E0 A1 A2).
```
