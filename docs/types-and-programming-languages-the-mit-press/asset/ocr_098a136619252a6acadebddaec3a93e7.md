To invoke the methods of counter and reset counter objects, we instantiate the polymorphic method invocation functions with the appropriate interface signature, CounterM or ResetCounterM (assuming sendget and sendreset have been defined analogously).

```
sendget [CounterM] (sendinc [CounterM] c);
▶ 6 : Nat
sendget [ResetCounterM]
(sendreset [ResetCounterM]
(sendinc [ResetCounterM] rc));
▶ 0 : Nat
```

# 32.5.2 EXERCISE [RECOMMENDED, **]: Define sendget and sendreset.

# 32.6 Simple Classes

Now let us consider classes, beginning (as we did in Chapter 18) with simple classes without self.

In §18.6, we defined a simple class (for the imperative object encoding, where objects were records of methods) to be a function from states to objects—a way of manufacturing multiple objects with the same methods but each with a freshly allocated set of instance variables. In this chapter, an object is more than just a record of methods: it includes a representation type and a state as well. On the other hand, since this is a purely functional model, each of the methods takes the state as a parameter (and, if necessary, returns an object with an updated state), so we don't need to pass the state to the class at object-creation time. In fact, a class here—given that we are still assuming that all objects use the same representation type—can be viewed as simply a record of methods,

```
counterClass =
{get = λr:CounterR. r.x,
 inc = λr:CounterR. {x=succ(r.x)}}
as CounterR→Nat;
▶ counterClass : {get:CounterR→Nat, inc:CounterR→CounterR}
```

or, using the CounterM operator to write the annotation more tersely:

```
counterClass =
{get = λr:CounterR. r.x,
 inc = λr:CounterR. {x=succ(r.x)}}
as CounterM CounterR;
```