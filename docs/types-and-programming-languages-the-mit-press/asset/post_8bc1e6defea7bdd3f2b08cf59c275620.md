
and then X is substituted into the body of CounterM, yielding

```
{∃X, {state:X, methods:{get:X→Nat, inc:X→X}}}.
```

If we split ResetCounter in the same way,

```
ResetCounterM = λR. {get: R→Nat, inc:R→R, reset:R→R};
ResetCounter = Object ResetCounterM;
```

then we have not only

```
ResetCounter <: Counter
```

as before but also

```
ResetCounterM <: CounterM
```

by the rules above for subtyping between type operators. That is, our separation of object types into generic boilerplate plus a specific interface gives us a meaningful sense of interface subtyping that is separate from the subtype relations between complete object types.

Interface subtyping is closely related—both conceptually and technically—to the idea of matching introduced by Bruce et al. (1997) and further studied by Abadi and Cardelli (1995; 1996).

## 32.5 Sending Messages to Objects

We can now repair the broken version of sendinc from §32.3 by abstracting over sub-interfaces of CounterM rather than sub-types of Counter.

```
sendinc =
ΛM:<:CounterM. Λc:Object M.
let {X, b} = c in
{*X,
{state = b.methods.inc(b.state),
methods = b.methods}
as Object M;
```

+   ▶ sendinc : ∀M:<:CounterM. Object M → Object M

Intuitively, the type of sendinc can be read “give me an object interface refining the interface of counters, then give me an object with that interface, and I’ll return you another object with the same interface.”

### 32.5.1 EXERCISE [★]: Why is this sendinc well typed whereas the previous one was not?

To invoke the methods of counter and reset counter objects, we instantiate the polymorphic method invocation functions with the appropriate interface signature, CounterM or ResetCounterM (assuming sendget and sendreset have been defined analogously).

```
sendget [CounterM] (sendinc [CounterM] c);
▶ 6 : Nat
sendget [ResetCounterM]
(sendreset [ResetCounterM]
(sendinc [ResetCounterM] rc));
▶ 0 : Nat
```

### 32.5.2 EXERCISE [RECOMMENDED, **]: Define sendget and sendreset.

## 32.6 Simple Classes

Now let us consider classes, beginning (as we did in Chapter 18) with simple classes without self.

In §18.6, we defined a simple class (for the imperative object encoding, where objects were records of methods) to be a function from states to objects—a way of manufacturing multiple objects with the same methods but each with a freshly allocated set of instance variables. In this chapter, an object is more than just a record of methods: it includes a representation type and a state as well. On the other hand, since this is a purely functional model, each of the methods takes the state as a parameter (and, if necessary, returns an object with an updated state), so we don't need to pass the state to the class at object-creation time. In fact, a class here—given that we are still assuming that all objects use the same representation type—can be viewed as simply a record of methods,

```
counterClass =
{get = λr:CounterR. r.x,
 inc = λr:CounterR. {x=succ(r.x)}}
as {get:CounterR→Nat, inc:CounterR→CounterR};
▶ counterClass : {get:CounterR→Nat, inc:CounterR→CounterR}
```

or, using the CounterM operator to write the annotation more tersely:

```
counterClass =
{get = λr:CounterR. r.x,
 inc = λr:CounterR. {x=succ(r.x)}}
as CounterM CounterR;
```

+   ▶ counterClass : CounterM CounterR

We build instances of such classes by supplying an initial value for the state and packaging this state with the methods (i.e., the class) into an object.

```
c = {*CounterR,
 {state = {x=0},
 methods = counterClass}}
 as Counter;
```

+   ▶ c : Counter

Defining a subclass is simply a matter of building a new record of methods, copying some of its fields from a previously defined one.

```
resetCounterClass =
  let super = counterClass in
  {get = super.get,
   inc = super.inc,
   reset = λr:CounterR. {x=0}}
  as ResetCounterM CounterR;
```

+   ▶ resetCounterClass : ResetCounterM CounterR

To generalize these simple classes to handle the same sorts of examples that we closed with in Chapter 18, two more things are needed: the ability to add new instance variables in subclasses, and a treatment of self. The next two sections address the first of these; §32.9 closes the chapter with a treatment of self.

## 32.7 Polymorphic Update

To add instance variables to classes, we need to add one new mechanism—a primitive for in-place polymorphic update of record fields and an associated refinement to record types. The need for these features arises from the fact that allowing variation in instance variables between classes means making superclasses polymorphic in the instance variables of their subclasses. Let us look at how this happens.

Suppose that we want to define a subclass of resetCounterClass, adding a backup method that saves the current value of the counter and changing the behavior of reset to revert to this saved value instead of to a constant initial value. To hold this saved value, we will need to extend our state type from {x:Nat} to {x:Nat, old:Nat}. This difference in representations immediately creates a technical difficulty. Our ability to reuse the inc method

from resetCounterClass when defining backupCounterClass depends on this method behaving the same in both classes. However, if the sets of instance variables are different, then it does not behave quite the same: the inc of a ResetCounter expects a state of type {x:Nat} and returns a new state of the same type, while the inc of BackupCounter expects and produces states of type {x:Nat, old:Nat}.

To resolve this difficulty, it suffices to observe that the inc method does not really need to know that the state type is {x:Nat} or {x:Nat, old:Nat}, but only that the state contains an instance variable x. In other words, we can unify these two methods by giving them both type ∀X<:{x:Nat}. X→X.

Now the same difficulty arises with states as with whole objects in §32.3: the type ∀X<:{x:Nat}. X→X in our present language is inhabited only by the identity function. Again, to address this difficulty, we need some mechanism that permits a more precise form of bounded quantification; here, the most direct mechanism is to add a primitive for polymorphic update of record fields.1 If r is a record with field x of type T and t is a term of type T, then we write r.x=t to mean "a record that is just like r except that its x field has the value t." Note that this is a purely functional form of update operation--it does not change r, but instead makes a clone with a different x field.

Using this record update primitive, a function that captures the intended behavior of the inc method body can be written roughly as follows:

```
f = \X<:{a:Nat}. \r:X. r <- a = succ(r.a);
```

However, we have to be a little careful. A naive typing rule for the update operator would be:

```
Γ |- r : R   Γ |- t : T
-------------------------
Γ |- r <- l = t : R
```

But this rule is unsound. For example, suppose we have:

```
s = {x={a=5,b=6},y=true};
```

Since s : {x:{a:Nat,b:Nat},y:Bool}, and {x:{a:Nat,b:Nat},y:Bool} <: {x:{a:Nat},y:Bool}, the above rule would allow us to derive

```
s <- x = {a=8} : {x:{a:Nat,b:Nat},y:Bool},
```

which would be wrong, since s <- x = {a=8} reduces to {x={a=8},y=true}.

This problem was caused by the use of depth subtyping on the field x to derive {x:{a:Nat,b:Nat},y:Bool} <: {x:{a:Nat}}. Depth subtyping should

2. As before, there are actually several ways of achieving similar effects--by introducing different primitives (some are listed in §32.10), or by using polymorphism, as in Pierce and Turner (1994)--a notationally heavier but theoretically more elementary alternative. The one used here is chosen for its simplicity, and because it fits naturally with the examples that follow.

### New syntactic forms

t ::= ... | { l_i = t_i }_{i \in 1..n} | t.l | t <- l = t
terms:
field update

T ::= ... | { l_i : T_i }_{i \in 1..n}
types:
type of records

l ::= # | omitted
invariant (updatable) field
covariant (fixed) field
omitted

### New subtyping rules

Γ |- { l_i : T_i }_{i \in 1..n} <: { l_j : S_j }_{j \in 1..m} (S-RCDWIDTH)
for each i if i != #, then Γ |- T_i <: S_i
Γ |- { l_i : T_i }_{i \in 1..n} <: { l_j : T_j }_{j \in 1..n} (S-RCDDEPTH)
Γ |- { ... l_i : S_i ... } <: { ... l_j : S_j ... } (S-RCDVARIANCE)

### New evaluation rules

{ l_j }_{j \in J} = { l_j }_{j \in 1..n} - { l } \/ v
--> { t_j }_{j \in J=v} [ l_j \mapsto v_j ] { l_k \mapsto v_k }_{k \in 1..n} (E-UPDATEV)
{ l_i }_{i \in 1..n} = v_i [ l_i \mapsto l_j ] . l_j \downarrow v_j (E-PROJRCD)
t_j \downarrow t'_j
{ l_i }_{i \in 1..n} = v_i [ l_i \mapsto l_j ] , t_j \downarrow t'_j , l_k = t_k [ k \in 1..n } --> { l_i }_{i \in 1..n} = v_i [ l_i \mapsto l_j ] , t'_j \downarrow t'_j , l_k = t_k [ k \in 1..n } (E-RCD)

### New typing rules

for each i Γ |- t_i : T_i
Γ |- { l_i : t_i }_{i \in 1..n} : { l_i : T_i }_{i \in 1..n} (T-RCD)
Γ |- t : { l_i : T_i }_{i \in 1..n}
Γ |- t . l_j : T_j (T-PROJ)
Γ |- r : R   Γ |- R <: { # l_j : T_j }
Γ |- t : T_j
Γ |- r <- l_j = t : R (T-UPDATE)

Figure 32-1: Polymorphic update
