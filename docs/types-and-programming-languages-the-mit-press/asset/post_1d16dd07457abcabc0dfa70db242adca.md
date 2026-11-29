
"send capability" on its access channel (the receive capability is needed only by the server process itself).

With just Source types, the join algorithm remains complete when refined as follows (we also need the Ref clause from above; analogous clauses are added to the meet algorithm):

```
S v T = {
... Source(J1) if S = Ref(S1) T = Ref(T1)
      S1 v T1 = J1
... Source(J) if S = Source(S1) T = Source(T1)
      S1 v T1 = J1
... Source(J) if S = Ref(S1) T = Source(T1)
      S1 v T1 = J1
... Source(J1) if S = Source(S1) T = Ref(T1)
      S1 v T1 = J1
... ...
}
```

A different solution (suggested by Hennessy and Riely, 1998) is to refine the Ref type constructor so that, instead of one argument, it takes two: the elements of Ref S T are reference cells that can be used to store elements of type S and retrieve elements of type T. The new Ref is contravariant in its first parameter and covariant in its second. Now Sink S can be defined as an abbreviation for Ref S Top, and Source T can be defined as Ref Bot T.

## 16.4.1 SOLUTION: YES:

```
Γ |- t1 : T1 T1 = Bot
Γ |- t2 : T2 Γ |- t3 : T3 T2 v T3 = T
-------------------------------------- (TA-If)
Γ |- if t1 then t2 else t3 : T
```

The alternative rule

```
Γ |- t1 : T1 T1 = Bot
Γ |- t2 : T2 Γ |- t3 : T3
-------------------------------------- (TA-If)
Γ |- if t1 then t2 else t3 : Bot
```

is appealing, and would be safe (since Bot is empty, the evaluation of t1 can never yield a regular result, but this rule would assign some types to terms that cannot be assigned by the declarative typing rules; choosing it would break Theorem 16.2.4.

## 17.3.1 SOLUTION: The solution just requires transcribing the algorithms from Exercise 16.3.2.

```
let rec join tyS tyT =
match (tyS,tyT) with
(TyArr(tyS1,tyS2),TyArr(tyT1,tyT2)) ->
(try TyArr(meet tyS1 tyT1, join tyS2 tyT2)
with Not_found -> TyTop)
| (TyBool,TyBool) ->
TyBool
| (TyRecord(fs), TyRecord(ft)) ->
let labelsS = List.map (fun (li,_) -> li) fs in
let labelsT = List.map (fun (li,_) -> li) ft in
let commonLabels =
List.find_all (fun l -> List.mem l labelsT) labelsS in
let commonFields =
List.map (fun li ->
let tyS = List.assoc li fs in
let tyT = List.assoc li ft in
(li, join tyS tyT))
commonFields in
TyRecord(commonFields)
| _ ->
TyTop

and meet tyS tyT =
match (tyS,tyT) with
(TyArr(tyS1,tyS2),TyArr(tyT1,tyT2)) ->
TyArr(join tyS1 tyT1, meet tyS2 tyT2)
| (TyBool,TyBool) ->
TyBool
| (TyRecord(fs), TyRecord(ft)) ->
let labelsS = List.map (fun (li,_) -> li) fs in
let labelsT = List.map (fun (li,_) -> li) ft in
let allLabels =
List.append
labelsS
(List.find_all
(fun l -> not (List.mem l labelsS)) labelsT) in
let all =
List.map (fun li ->
if List.mem li allLabels then
let tyS = List.assoc li fs in
let tyT = List.assoc li ft in
(li, meet tyS tyT)
else if List.mem li labelsS then
(li, List.assoc li fs)
else
(li, List.assoc li ft))
allLabels in
TyRecord(allFields)
| _ -> raise Not_found

let rec typeof ctx t =
match t with
...
| TmTrue(fi) ->
TyBool
| TmFalse(fi) ->
TyBool
| TmIf(fi,t1,t2,t3) ->
if subtype (typeof ctx t1) TyBool then
join (typeof ctx t2) (typeof ctx t3)
else error fi "guard of conditional not a boolean"
```

## 17.3.2 SOLUTION: See the rcssubot implementation.

## 18.6.1 SOLUTION:

```
DecCounter = {get:Unit->Nat, inc:Unit->Unit, reset:Unit->Unit,
dec:Unit->Unit};

decCounterClass =
\r:CounterRep.
let super = resetCounterClass r in
{get = super.get,
inc = super.inc,
reset = super.reset,
dec = \_:Unit. r.x:=pred(!r.x))};
```

## 18.7.1 SOLUTION:

```
BackupCounter2 = {get:Unit->Nat, inc:Unit->Unit,
reset:Unit->Unit, backup: Unit->Unit,
reset2:Unit->Unit, backup2: Unit->Unit};

BackupCounterRep2 = {x: Ref Nat, b: Ref Nat, b2: Ref Nat};

backupCounterClass2 =
\r:BackupCounterRep2.
let super = backupCounterClass r in
{get = super.get, inc = super.inc,
reset = super.reset, backup = super.backup,
reset2 = \_:Unit. r.x:=!(r.b2),
backup2 = \_:Unit. r.b2:=(!r.x)};
```

## 18.11.1. SOLUTION:

```
instrCounterClass =
\r:InstrCounterRep.
\self: Unit -> InstrCounter.
\_ : Unit.
let super = setCounterClass r self unit in
{get = \_ : Unit. (r.a:=succ((!r.a)); super.get unit),
set = \i:Nat. (r.a:=succ((!r.a)); super.set i),
inc = super.inc,
accesses = \_ : Unit. !(r.a)};
```

```
ResetInstrCounter = {get:Unit -> Nat, set:Nat -> Unit,
inc:Unit -> Unit, accesses:Unit -> Nat,
reset:Unit -> Unit};
```

```
resetInstrCounterClass =
\r:InstrCounterRep.
\self: Unit -> ResetInstrCounter.
\_ : Unit.
let super = instrCounterClass r self unit in
{get = super.get,
set = super.set,
inc = super.inc,
accesses = super.accesses,
reset = \_ : Unit. r.x:=0);
```

```
BackupInstrCounter = {get:Unit -> Nat, set:Nat -> Unit,
inc:Unit -> Unit, accesses:Unit -> Nat,
backup:Unit -> Unit, reset:Unit -> Unit};
```

```
BackupInstrCounterRep = {x: Ref Nat; a: Ref Nat, b: Ref Nat};
```

```
backupInstrCounterClass =
\r:BackupInstrCounterRep.
\self: Unit -> BackupInstrCounter.
\_ : Unit.
let super = resetInstrCounterClass r self unit in
{get = super.get,
set = super.set,
inc = super.inc,
accesses = super.accesses,
reset = \_ : Unit. r.x:=!(r.b),
backup = \_ : Unit. r.b:=!(r.x));
```

```
newBackupInstrCounter =
  \_:Unit. let r = {x=ref 1, a=ref 0, b=ref 0} in
  fix (backupInstrCounterClass r) unit;
```

## 18.13.1 SOLUTION: One way to test for identity is using reference cells. We extend the internal representation of our objects with an instance variable id of type Ref Nat

```
IdCounterRep = {x: Ref Nat, id: Ref (Ref Nat)};
```

and an id method that just returns the id field:

```
IdCounter = {get:Unit->Nat, inc:Unit->Unit, id:Unit->(Ref Nat)};
idCounterClass =
  \r:IdCounterRep.
    {get = \_:Unit. !(r.x),
     inc = \_:Unit. r.x:=succ(!(r.x)),
     id = \_:Unit. !(r.id)};
```

Now, the sameObject function takes two objects with id methods and checks whether the references returned by the id methods are the same.

```
sameObject =
  \a:(id:Unit->(Ref Nat)). \b:(id:Unit->(Ref Nat)).
    ((b.id unit) := 1;
     (a.id unit) := 0;
     iszero (!(b.id unit)));
```

The trick here is using aliasing to test whether two reference cells are the same: we make sure the second is non-zero, assign zero to the first, and test the second to see whether it has become zero.

## 19.4.1 SOLUTION: Since every class declaration must include an extends clause, and since these clauses are not allowed to be cyclic, the chain of extends clauses from every class must eventually end with Object.

## 19.4.2 SOLUTION: One obvious improvements would be to combine the three typing rules for casting into one

```
Γ ⊢ t₀ : D
---------------- (T-CAST)
Γ ⊢ (C)t₀ : C
```

and drop the concept of stupid casts. Another would be to omit constructors, since they do nothing anyway.

## 19.4.6 SOLUTION:

- 1. The formulation of interfaces for FJ is routine.

- 2. Suppose we declare the following interfaces:

```
interface A {}
interface B {}
interface C extends A,B {}
interface D extends A,B {}
```

Then C and D have both A and B as common upper bounds, but no least upper bound.

- 3. Instead of the standard algorithmic rule for conditional expressions,

\(\frac{\Gamma \vdash t_1 : \mathsf{boolean} \quad \Gamma \vdash t_2 : \mathsf{E}_2 \quad \Gamma \vdash t_3 : \mathsf{E}_3}{\Gamma \vdash \mathsf{if}\ t_1\ \mathsf{?}\ t_2\ \mathsf{:}\ t_3 : \mathsf{E}_2 \vee \mathsf{E}_3}\)

Java uses the following restricted rules:

| Rule | Conclusion |
| :--- | :--- |
| \(\frac{\Gamma \vdash t_1 : \mathsf{boolean} \quad \Gamma \vdash t_2 : \mathsf{E}_3 \quad \Gamma \vdash t_3 : \mathsf{E}_3}{\Gamma \vdash \mathsf{if}\ t_1\ \mathsf{?}\ t_2\ \mathsf{:}\ t_3 : \mathsf{E}_3}\) | |
| \(\frac{\Gamma \vdash t_1 : \mathsf{boolean} \quad \Gamma \vdash t_2 : \mathsf{E}_2 \quad \Gamma \vdash t_3 : \mathsf{E}_3}{\Gamma \vdash \mathsf{if}\ t_1\ \mathsf{?}\ t_2\ \mathsf{:}\ t_3 : \mathsf{E}_2 \lll \mathsf{E}_3}\) | |
| \(\frac{\Gamma \vdash t_1 : \mathsf{boolean} \quad \Gamma \vdash t_2 : \mathsf{E}_2 \quad \Gamma \vdash t_3 : \mathsf{E}_3}{\Gamma \vdash \mathsf{if}\ t_1\ \mathsf{?}\ t_2\ \mathsf{:}\ t_3 : \mathsf{E}_2}\) | |

These are intuitively sound, but they interact poorly with the small-step style of operational semantics used for FJ—the type preservation property is actually false! (It is easy to construct an example that shows this.)

## 19.4.7 SOLUTION: Surprisingly, handling super is harder than handling self, since we need some way of remembering what class the “currently executing method body” came from. There are at least two ways to accomplish this:

- 1. Annotate terms with some indication of where super references should be looked up.

- 2. Add a preprocessing step in which the whole class table is rewritten, transforming references to super into references to this with “mangled” names indicating which class they come from.

## 19.5.1 SOLUTION: Before giving the main proof, we develop some required lemmas. As always, the critical one (A.14) relates typing and substitution.

## A.13 LEMMA: If \(mtype(m, D) = \overline{C} \to C_0\), then \(mtype(m, C) = \overline{C} \to C_0\) for all \(C \lll D\).

Proof: Straightforward induction on the derivation of \(C \lll D\). Note that, whether m is defined in \(CT(C)\) or not, \(mtype(m, C)\) should be the same as \(mtype(m, E)\) where \(CT(C) = \mathsf{class}\ C\ \mathsf{extends}\ E\ \{\dots\}\).
