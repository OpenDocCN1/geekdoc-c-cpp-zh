when actor a finishes processing the `world()` message, any occurrences of token `t2` in the network will be set to the returned value of `world()`.

# 9.2.4.2 First-Class Continuations

First-class continuations enable a message to delegate returning a value (to set pending tokens) to another actor's message. For example, `b <- m2() @ currentContinuation();` executed in actor a's `m1` message handler means that the return value of `m1` will be produced by `b`'s `m2` message handler, which should then have a compatible return type with `m1`. This is illustrated by the code

```
```
behavior A { ...
   int m1() {
      b <- m2() @
         currentContinuation;
   }
}
```
```

```
```
behavior B { ...
   int m2() { return 1; }
}
```
```

which allows the "client" code

```
token t = a<-m1(); c<-m3(t); ...
```

to behave just like

```
token t = b<-m2(); c<-m3(t); ...
```

would, where any appearances of token `t` will be set to a value only after actor `b` has finished processing message `m2`.

To obtain the desired semantics of first-class continuations, we convert the SALSA first-class continuation code

```
```
b <- m2()@
currentContinuation;
```
```

into the following equivalent FS code:

```
```
token t' = b <- m2();
return t';
```
```

This translation from SALSA to FS eliminates the need for `currentContinuation` as a keyword in the language, and instead it uses `named tokens` (e.g., `t'`) and a uniform syntax for message sending and returning values.