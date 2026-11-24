# ### 9.3.2 Join Continuations

Join blocks in SALSA enable to program rendezvous-like interaction patterns. Several independent activities are barrier-synchronized so that only after all of them have finished execution does a given join continuation become enabled.

For example, consider the following code:

```
Searcher[] actors = { searcher0, searcher1, searcher2 };
join (
    for (int i=0; i < actors.length; i++) {
        actors[i] <- find( phrase );
    }
) @ customer <- output( token );
```

This code sends the find( phrase ) message to each actor in the actors array and after all the searcher actors have processed their respective messages, the output message is sent to the customer. The set of individual results (or tokens) is combined as a single array of tokens and sent as an argument to the output message.

# ### 9.3.3 Delegation through First-Class Continuations

First-class continuations enable actors to delegate computation to a third party independently of the current processing context. For example, consider the following code fragment:

```
behavior A(
    int m(...){
        b <- n(...) @ currentContinuation;
    }
    ...
)
```

An instance a of this behavior A, when processing message m asks (delegates) actor b to respond to this message m on its behalf by processing its message n. In this example, actor b's message handler for n should return a value of type int.

Let us consider an example:

```
behavior Calculator (
    int fib(int n) {
        Fibonacci f = new Fibonacci();
        f <- compute(n) @ currentContinuation;
    }
)
```