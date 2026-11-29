As in §18.9, the Unit argument to the class is used to postpone evaluation during the fix operation that creates the methods of an object. The type of self includes a matching Unit abstraction.

To build an object from this class, we take the fixed point of the function counterClass and apply it to unit.

```
c = {*CounterR,
   (state = {#x=0},
    methods = fix (counterClass [CounterR]) unit)}
   as Object CounterM;
```

+   - c : Counter

We next define a subclass offering a set operation, with the following interface:

```
SetCounterM = λR. {get: R→Nat, set:R→Nat→R, inc:R→R};
```

The implementation of setCounterClass defines a set method and uses the set and get methods from self in the implementation of its inc method:

```
setCounterClass =
  λR:<CounterR.
  λself: Unit→SetCounterM R.
  λ:Unit.
    let super = counterClass [R] self unit in
    {get = super.get,
     set = As:R. λm:Nat. s→x=n,
     inc = As:R. (self unit).set s (succ((self unit).get s))}
    as SetCounterM R;
```

Finally, bringing together all the mechanisms from the chapter, we can build a subclass of instrumented counters whose set operation counts the number of times that it has been called.

```
InstrCounterM = λR. {get: R→Nat, set:R→Nat→R, inc:R→R, accesses:R→Nat};
```

```
InstrCounterR = {#x:Nat,#count:Nat};
```

```
instrCounterClass =
  λR:<InstrCounterR.
  λself: Unit→InstrCounterM R.
  λ:Unit.
    let super = setCounterClass [R] self unit in
    {get = super.get,
```