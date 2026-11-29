```
newBackupInstrCounter =
  \λ:Unit. let r = {x=ref 1, a=ref 0, b=ref 0} in
  fix (backupInstrCounterClass r) unit;
```

**18.13.1 SOLUTION:** One way to test for identity is using reference cells. We extend the internal representation of our objects with an instance variable id of type Ref Nat

```
IdCounterRep = {x: Ref Nat, id: Ref (Ref Nat)};
```

and an id method that just returns the id field:

```
IdCounter = {get:Unit->Nat, inc:Unit->Unit, id:Unit->(Ref Nat)};
idCounterClass =
  λr.IdCounterRep.
    {get = λ:Unit. !(r.x),
     inc = λ:Unit. r.x:=succ(!(r.x)),
     id = λ:Unit. !(r.id)};
```

Now, the sameObject function takes two objects with id methods and checks whether the references returned by the id methods are the same.

```
sameObject =
  λa:(id:Unit->(Ref Nat)). λb:(id:Unit->(Ref Nat)).
    ((b.id unit) := 1;
     (a.id unit) := 0;
     iszero (!(b.id unit)));
```

The trick here is using aliasing to test whether two reference cells are the same: we make sure the second is non-zero, assign zero to the first, and test the second to see whether it has become zero.

**19.4.1 SOLUTION:** Since every class declaration must include an extends clause, and since these clauses are not allowed to be cyclic, the chain of extends clauses from every class must eventually end with Object.

**19.4.2 SOLUTION:** One obvious improvements would be to combine the three typing rules for casting into one

```
Γ ⊢ t₀ : D
---------------- (T-CAST)
Γ ⊢ (C)t₀ : C
```

and drop the concept of stupid casts. Another would be to omit constructors, since they do nothing anyway.

# **19.4.6 SOLUTION:**

+   1. The formulation of interfaces for FJ is routine.