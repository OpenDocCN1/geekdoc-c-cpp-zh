```
set = \s:R. \n:Nat.
    let r = super.set s n in
    r-count=succ(r.count),
    inc = super.inc,
    accesses = \s:R. s.count}
    as InstrCounterM R;
```

Note that calls to inc are included in the access count, since inc is implemented in terms of the set method from self.

To wrap up, let's build an instrumented counter object and send it some messages.

```
ic = {*InstrCounterR,
    state = {#x=0,#count=0},
    methods = fix (instrCounterClass [InstrCounterR]) unit)}
    as Object InstrCounterM;
```

+   > ic : Object InstrCounterM

```
sendaccesses [InstrCounterM] (sendinc [InstrCounterM] ic);
```

+   > 1 : Nat

# 32.9.1 EXERCISE (RECOMMENDED, ***): Define a subclass of instrCounterClass that adds backup and reset methods.

# 32.10 Notes

The first “purely functional” interpretation of objects in a typed lambda-calculus was based on recursively-defined records; it introduced by Cardelli (1984) and studied in many variations by Kamin and Reddy (Reddy, 1988; Kamin and Reddy, 1994), Cook and Palsberg (1989), and Mitchell (1990a). In its untyped form, this model was used rather effectively for the denotational semantics of untyped object-oriented languages. In its typed form, it was used to encode individual object-oriented examples, but it caused difficulties with uniform interpretations of typed object-oriented languages. The most successful effort in this direction was carried out by Cook and his co-workers (Cook, Hill, and Canning, 1990; Canning, Cook, Hill, and Olthoff, 1989a; Canning, Cook, Hill, Olthoff, and Mitchell, 1989b).

Pierce and Turner (1994) introduced an encoding that relied only on a type system with existential types, but no recursive types. This led Hofmann and Pierce (1995b) to the first uniform, type-driven interpretation of objects in a functional calculus. At the same conference, Bruce presented a paper (1994)