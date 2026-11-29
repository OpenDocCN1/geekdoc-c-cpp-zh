
## 32 Case Study: Purely Functional Objects

Our final case study continues the development of the existential object model. This model was introduced briefly in §24.2, which showed how existential packages could be regarded as simple objects, and compared the properties of this style of abstraction with the use of existentials to implement more conventional abstract data types. In this chapter, we use the tools developed in the past few chapters (type operators and higher-order subtyping, plus one new feature, polymorphic update, that we introduce in §32.7) to extend these simple existential objects to a set of idioms offering the flexibility of full-blown object-oriented programming, including classes and inheritance.

### 32.1 Simple Objects

Let us begin by recalling, from §24.2, the type of purely functional Counter objects:

```
Counter = {∃X, {state:X, methods:{get:X→Nat, inc:X→X}}};
```

The elements of this type are packages with a hidden state type X, a state of type X, and a record of methods {get:X→Nat, inc:X→X}.

For the first few sections of this chapter, we will use the type {X→Nat} as the representation type of all our objects. (In §32.8 we will see how to define objects with multiple instance variables, as well as classes that add new instance variables.) We will consistently use the abbreviation CounterR when we are talking about the internal state type.

```
CounterR = {X→Nat};
```

A counter object is an element of the type Counter, defined according to the rule for existential introduction (T-Pack in Figure 24-1).

The examples in this chapter are terms of Fc<: (Figure 31-1) with records (11-7), numbers (8-2) and polymorphic update (32-1). The associated OCaml implementation is fullUpdate.

```
c = {*CounterR,
  {state = {x=5},
   methods = {get = λr:CounterR. r.x,
              inc = λr:CounterR. {x=succ(r.x)}}}} as Counter;
```

► c : Counter

Invoking the methods of a Counter involves unpacking it, selecting the appropriate field from its methods, and applying it to the state,

```
sendget = λc:Counter.
let {X,body} = c in
body.methods.get(body.state);
```

► sendget : Counter → Nat

and finally (in the case of inc, which must return a new object, not just a bare number) repackaging the result into a new object with the same representation type and methods as the original.

```
sendinc = λc:Counter.
let {X,body} = c in
{*,
 (state = body.methods.inc(body.state),
  methods = body.methods)} as Counter;
```

► sendinc : Counter → Counter

These basic functions can be used to build up more complex terms that manipulate Counter objects.

```
addthree = λc:Counter. sendinc (sendinc (sendinc c));
```

► addthree : Counter → Counter

### 32.2 Subtyping

A pleasant feature of this existential encoding of objects is that the subtype inclusions that we expect between object types follow directly from the subtyping rules for existentials and records. To type check this, recall (from 26-3) the subtyping rule for existential types:

```
Γ ⊢ {∃X<:U1. S2} <: {∃X<:U2. T2} (S-SOME)
```

This rule tells us immediately that if we define an object type with more methods than Counter, e.g.,

- 1. We use only the kernel variant of the rule here; the power of the full version is not needed. In fact, we do not need bounded existentials at all in this chapter—the bounds of all our existentials are Top.

```
ResetCounter =
{∃X, {state:X, methods:{get: X→Nat, inc:X→X, reset:X→X}}};
```

then it will be a subtype of Counter, i.e., ResetCounter <: Counter. This means that, if we define a reset counter object,

```
rc = {*CounterR,
 state = {x=0},
 methods = {get = λr:CounterR. r.x,
 inc = λr:CounterR. {x=succ(r.x)},
 reset = λr:CounterR. {x=0}}} as ResetCounter;
```

► rc : ResetCounter

we can use subsumption to pass this object to functions defined on Counter, such sendget, sendinc, and addthree:

```
rc3 = addthree rc;
```

► rc3 : Counter

Notice, though, that we lose type information when we do this: the type of rc3 here is just Counter, not ResetCounter.

### 32.3 Bounded Quantification

Of course, it was precisely this sort of information loss due to subsumption that motivated the introduction of bounded quantification in Chapter 26. However, bounded quantification by itself is not quite enough—to be useful in addressing the problem at hand, it needs to be enriched with some additional mechanism.

To see why, observe that the obvious refinement of the type of sendinc using bounded quantification is ∀C<:Counter. C→C. If we had a sendinc of this type, then we could write addthree as

```
addthree = ΛC:<:Counter. λc:C.
 sendinc [C] (sendinc [C] (sendinc [C] c));
```

► addthree : ∀C<:Counter. C→C

and apply it to rc to obtain a result of type ResetCounter.

```
rc3 = addthree [ResetCounter] rc;
```

► rc3 : ResetCounter

Unfortunately, there is no way to write such a function—or rather, no way to write a function that behaves the way we want and give it this type. We can, of course, write an identity function that belongs to this type,

```
wrongsendinc = \C<:Counter. \c:C. c ;
```

► wrongsendinc : \C<:Counter. C→C

but if we try to refine the real implementation of sendinc from above by adding a bounded type abstraction at the front, we get something that falls to typecheck.

```
sendinc =
\C<:Counter. \c:C.
let {X, body} = c in
{*X,
 {state = body.methods.inc(body.state),
 methods = body.methods}}
as C;
```

► Error: existential type expected

The problem here is in the last line. The annotation as C tells the typechecker “use the existential type C for the package being created here.” But C is not an existential type—it is a type variable. This is not just a silly restriction of the typing rules that we have defined—e.g., a consequence of the fact that the rules do not “know” that every subtype of an existential type is an existential type. On the contrary, it would actually be wrong to give the package type.

```
{*X,
 {state = body.methods.inc(body.state),
 methods = body.methods}}
```

the type C. Observe, for example, that the type

```
{∃X, {state:X, methods:{get:X→Nat, inc:X→X}, junk:Bool}}
```

is a subtype of Counter. But the package above certainly does not have this type: it lacks the field junk. So it is not the case that, for any subtype C of Counter, the body of sendinc above “really” has type C, if only the typing rules could see it. Indeed, it can be shown (e.g., by appealing to a denotational model for F<:—see Robinson and Tennent, 1988) that, in pure F<:, types of the form ∀C<:T.C→C contain only identity functions of C.

Several ways of addressing this shortcoming of F<: have been proposed. One possibility is to move from F<: to F2ω and use higher-order bounded quantification to give yet more refined types to functions like sendinc. Another possibility is to keep the type ∀C:<:Counter.C→C, but to add features to the language that can be used to build interesting inhabitants of this type. A final possibility is simply to add references to the language. However, we have already gone down that path in Chapter 27; the aim in the present chapter is to experiment with what can be achieved—and how to achieve it—in a purely functional setting.

The development that follows combines two of these methods—F^ω to address the problem with quantification over object types that we noticed in the previous section, and a new primitive for polymorphic record update (defined in §32.7) to address a related problem that arises in the treatment of instance variables (§32.8).

### 32.4 Interface Types

Using type operators, we can express Counter as the combination of two pieces

```
Counter = Object CounterM;
```

where

```
CounterM = \R. {get: R→Nat, inc:R→R};
```

is a type operator of kind *=>* representing the specific method interface of counter objects and

```
Object = \M:*→*. {\exists X, {state:X, methods:M X}};
```

is a type operator of kind (*=>*)=>* that captures the common structure of all object types. What we achieve by this reformulation is a separation of the varying part (the method interface), where we want to allow subtyping, from the fixed skeleton of objects (the existential packaging), and the pair of state and methods, where we do not because it gets in the way of the repackaging.

We need bounded quantification over a type operator to achieve this splitting because it allows us to pull out the method interface from an object type, even though the interface mentions the existentially bound state type X, by abstracting the method interface itself on X. The interface thus becomes a "parametric parameter." The iterated character of the parameterization here is reflected both in the kind of Object and in the steps by which the application Object CounterM is simplified: first, CounterM is substituted into the body of Object, yielding

```
{\exists X, {state:X, methods:(\R. {get: R→Nat, inc:R→R}) X}}
```
