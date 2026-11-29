To use a method of a counter object, we open the existential and apply the appropriate element of its methods to its state field. For example, to get the current value of c we can write:

```
let {X,body} = c in body.methods.get(body.state);
```

+   ▶ 5 : Nat

More generally, we can define a little function that “sends the get message” to any counter:

```
sendget = λc:Counter.
let {X,body} = c in
body.methods.get(body.state);
```

+   ▶ sendget : Counter → Nat

Invoking the inc method of a counter object is a little more complicated. If we simply do the same as for get, the typechecker complains

```
let {X,body} = c in body.methods.inc(body.state);
```

+   ▶ Error: Scoping error!

because the type variable X appears free in the type of the body of the let. Indeed, what we written doesn’t make intuitive sense either, since the result of the inc method is a bare internal state, not an object. To satisfy both the typechecker and our informal understanding of what invoking inc should do, we must take this fresh internal state and repackage it as a counter object, using the same record of methods and the same internal state type as in the original object:

```
c1 = let {X,body} = c in
{*X,
{state = body.methods.inc(body.state),
methods = body.methods}}
as Counter;
```

More generally, to “send the inc message” to a counter, we can write:

```
sendinc = λc:Counter.
let {X,body} = c in
{*X,
{state = body.methods.inc(body.state),
methods = body.methods}}
as Counter;
```

+   ▶ sendinc : Counter → Counter