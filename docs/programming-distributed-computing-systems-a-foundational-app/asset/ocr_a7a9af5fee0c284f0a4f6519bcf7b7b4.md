# 7.3.1 Unbounded Concurrency

One of the key differences between earlier models of concurrency—such as Petri nets, calculus of communicating systems (CCS), or communicating sequential processes (CSP)—and more recent ones is the latter’s ability to model unbounded concurrency. As discussed in section 7.2.1, unbounded concurrency is a prerequisite to model nonlinear lambda calculus expressions, including recursive computation.

The pi calculus provides unbounded concurrency through the replication operator, !. For example, the expression

```
!x
```

represents a process that can write infinitely often name x over channel c.

The actor model uses the new primitive to create new concurrency units. Combined with recursion in the lambda calculus, it can create infinitely many actors. For example, the actor program

```
let r = rec (\b.lm.
    seq( send(new(b), m),
         ready(b)))
in send(new(r), nil)
```

lets r represent a reproductive program that upon message reception creates another reproductive actor and forwards the message indefinitely.

The join calculus allows for unbounded concurrency by using recursive reaction rules. For example, the expression

```
def r () > c (x) | r () in r ()
```

creates infinitely many replicas of the atom c (x) in the multiset of molecules of the corresponding chemical abstract machine.

The ambient calculus, similarly to the pi calculus, supports unbounded concurrency through a replication operator, !. For example, the expression

```
!n[]
```

creates infinitely many ambients named n.

Figure 7.4 summarizes the key operators for unbounded concurrency in the different concurrency models we have studied in this part of the book.

# 7.3.2 Composability

Composability is the ability to compose larger more complex systems from smaller simpler ones. A key desirable aspect is that reasoning be modular, that is, properties