
counterADT : {*Counter = Nat,
 {new:Counter, get:Counter->Nat, inc:Counter->Counter}}

We can use this counter ADT exactly as we did before, binding its type and term components to the variables Counter and counter and then using the fields of counter to perform operations on counters

```
let {Counter,counter} = counterADT in
counter.get (counter.inc (counter.inc counter.new));
```

```
2 : Nat
```

Moreover, we are now permitted to use Counter values directly as numbers:

```
let {Counter,counter} = counterADT in
succ (succ (counter.inc counter.new));
```

```
4 : Nat
```

On the other hand, we are still not able to use numbers as Counters:

```
let {Counter,counter} = counterADT in
counter.inc 3;
```

```
Error: parameter type mismatch
```

In effect, in this version of the counter abstraction, we have chosen to make it easier for the outside world to use counters by revealing their representation, while retaining control over how counters can be created.

### 26.5.3 EXERCISE [***]: Suppose we want to define two abstract data types, Counter and ResetCounter, such that (1) both ADTs provide operations new, get, and inc, (2) ResetCounter additionally provides a reset operation that takes a counter and returns a new counter set to some fixed value, say 1, (3) clients of the two ADTs are allowed to use a ResetCounter in place of a Counter (i.e., we have ResetCounter <: Counter), and (4) nothing more is revealed to clients about how counters and reset counters are represented. Can this be accomplished using bounded existential packages?

We can make a similar refinement of our encodings of objects in terms of existentials from §24.2. There, the witness types of existential packages were used to represent the types of the internal states of objects, which were records of instance variables. By using a bounded existential in place of an unbounded one, we can reveal the names and types of some, but not all, of an object's instance variables to the outside world. For example, here is a counter object with a partially visible internal state that shows just its x field while restricting the visibility of its (not very interesting) private field:

```
c = {*x:Nat, private:Bool},
{state = {x=5, private=false},
 methods = {get = λs:{x:Nat}. s.x,
            inc = λs:{x:Nat}. {x = succ(s.x), private = s.private}}}
as {∃X:<:{x:Nat}, {state:X, methods: {get:X->Nat, inc:X->X}}};
c : {∃X:<:{x:Nat}, {state:X, methods: {get:X->Nat, inc:X->X}}}
```

As with our partially abstract counter ADT above, such a counter object gives us the choice of accessing its value either by invoking its get method or by directly reaching inside and looking at the x field of its state.

### 26.5.4 EXERCISE [**]*: Show how to extend the encoding of existentials in terms of universals from §24.3 to an encoding of bounded existentials in terms of bounded universals. Check that the subtyping rule S-SOME follows from the encoding and the subtyping rules for bounded universals. □

## 26.6 Notes

CLU (Liskov et al., 1977, 1981; Schaffert, 1978; Scheifler, 1978) appears to have been the earliest language with typesafe bounded quantification. CLU's notion of parameter bounds is essentially quantification-bounded quantification (§26.2) generalized to multiple type parameters.

The idea of bounded quantification in the form presented here was introduced by Cardelli and Wegner (1985) in the language Fun. Their "Kernel Fun" calculus corresponds to our kernel F<:. Based on earlier informal ideas by Cardelli and formalized using techniques developed by Mitchell (1984b), Fun integrated Girard-Reynolds polymorphism (Girard, 1972; Reynolds, 1974) with Cardelli's first-order calculus of subtyping (1984). The original Fun was simplified and slightly generalized by Bruce and Longo (1990), and again by Curien and Ghelli (1992), yielding the calculus we call full F<:. The most comprehensive paper on bounded quantification is the survey by Cardelli, Martini, Mitchell, and Scedrov (1994).

F<:< has been extended to include record types and richer notions of inheritance by Cardelli and Mitchell (1991), Bruce (Bruce, 1991), Cardelli (1992), and Canning, Cook, Hill, Olthoff, and Mitchell (1989b). Bounded quantification also plays a key role in Cardelli's programming language Quest (1991, Cardelli and Longo, 1991), in the Abel language developed at HP Labs (Canning, Cook, Hill, and Olthoff, 1989a; Canning, Cook, Hill, Olthoff, and Mitchell, 1989b; Canning, Hill, and Olthoff, 1988; Cook, Hill, and Canning, 1990), and in more recent designs such as GJ (Bracha, Odersky, Stoutamire, and Wadler, 1998), Pict (Pierce and Turner, 2000), and Funnel (Odersky, 2000).

The effect of bounded quantification on Church encodings of algebraic datatypes (§26.3) was considered by Ghelli (1990) and by Cardelli, Martini, Mitchell, and Scedrov (1994).

An extension of F<:< with intersection types (§15.7) was studied by Pierce (1991b, 1997b). A variant of the system with higher kinds was applied to the modeling of object-oriented languages with multiple inheritance by Compagnoni and Pierce (1996); its metatheoretic properties were analyzed by Compagnoni (1994).

## 27 Case Study: Imperative Objects, Redux

Chapter 18 developed a collection of idioms in a simply typed calculus with records, references, and subtyping, modeling the core of an imperative object-oriented programming style. At the end of that chapter (in §18.12) we spent some effort in improving the run-time efficiency of our objects by moving the work of building an object's method table from method invocation time to object creation time. In this chapter, we use bounded quantification to further improve the efficiency of the model.

The key idea in §18.12 was to pass a reference to the “self method table” to a class when we call it. The class uses this reference in defining its own methods, and we later back-patch the reference to point to the completed method table returned by the class. For example, if SetCounter and SetCounterRep are the public interface and the internal representation type of a class of counter objects with get, set, and inc methods,

```
SetCounterRep = {get:Unit->Nat, set:Nat->Unit, inc:Unit->Unit};
```

```
CounterRep = {x: Ref Nat};
```

then we can implement a class of set counters like this:

```
setCounterClass =
  λr:CounterRep. λself: Source SetCounter.
    {get = λ_:Unit. !(r.x),
     set = λi:Nat. r.x:=i,
     inc = λ_:Unit. {self.set
       (succ (!self.get))}};
```

```
setCounterClass : CounterRep → (Source SetCounter) → SetCounter
```

The examples in this chapter are terms of Fc<sub>c</sub> with records (Figure 15-3), and references (13-1). The associated OCaml implementation is fullsubref.

We use the type Source SetCounter instead of Ref SetCounter for the self parameter because, when we define a subclass of setCounterClass, this new class's self will have a different type. For example, if InstrCounter and InstrCounterRep are the interface and representation types for a class of instrumented counter objects,

```
InstrCounter = {get:Unit->Nat, set:Nat->Unit,
 inc:Unit->Unit, accesses:Unit->Nat};
```

```
InstrCounterRep = {x: Ref Nat, a: Ref Nat};
```

then we can define the class itself as follows:

```
instrCounterClass =
\r:InstrCounterRep. \self: Source InstrCounter.
let super = setCounterClass r self in
{get = super.get,
 set = \i:Nat. (r.a:=succ((!r.a)); super.set i),
 inc = super.inc,
 accesses = \_:Unit.
 (!r.a);
};
```

```
instrCounterClass : InstrCounterRep ->
 (Source InstrCounter) -> InstrCounter
```

The type of the self parameter here is Source InstrCounter, and we need to be able coerce from Source InstrCounter to Source SetCounter in order to pass this self as the self argument of setCounterClass when we build super. The covariant Source constructor permits this coercion, whereas the invariant Ref constructor would not.

However, as we observed at the end of §18.12, the efficiency of this model of classes is still not optimal. Since the same method table is associated with every object instantiated from a given class, we ought to be able to build this table just once, at class creation time, and re-use it every time an object is created. This would more accurately reflect the implementation conventions of real-world object-oriented languages, where an object does not carry any methods but just a pointer to a data structure representing its class, which is where the methods are actually stored.1

Another way of saying the same thing is to observe that the order of parameters to the classes above (first instance variables, then self) is backwards:

1. In fact, real-world object-oriented languages go one step further. Rather than calculating and storing a complete method table, each class stores just the methods that it adds or overrides with respect to its superclass. So the method table in our sense never gets built at all--at method invocation time, we simply walk up the class hierarchy, starting from the actual class of the receiver object, until we find a definition of the method we want. This kind of run-time search poses tricky problems for a static type analysis, and we will not deal with it here.
