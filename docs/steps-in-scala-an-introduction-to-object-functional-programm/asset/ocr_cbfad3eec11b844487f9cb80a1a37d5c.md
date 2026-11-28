time the accumulator is multiplied. The first time the actor is used, we store the return address to a local variable which is used to deliver the result at the end of the computation. This actor sends messages that are instances of the following case class:

```
case class Val(a: Actor, n: Int, m: Int)
```

The following actor is something like a front-end to the actor shown in Figure 7.10:

```
var factorial = actor {
    react {
        case InitVal(a,0) => a ! InitVal(a, 1)
        case InitVal(a,1) => a ! InitVal(a, 1)
        case InitVal(a,n) =>
            loopActor ! Val(self,1,n)
            react { case f: Int => a ! InitVal(a,f) }
    }
}
```

This actor uses instances of the following case class:

```
case class InitVal(a: Actor, n: Int)
```

Again actor factorial can be used as in the previous example.

Exercise 7.7 Modify the actors presented to compute the Fibonacci numbers.