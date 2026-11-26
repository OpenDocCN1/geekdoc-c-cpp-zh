Pledge also needs two methods: `then` to enable more actions and `catch` to handle errors. To simplify things just a little bit, we will allow users to `chain` as many `then`s as they want, but only allow one `catch`.

# 3.3 How can we chain operations together?

A fluent interface is a style of object-oriented programming in which the methods of an object return `this` so that method calls can be chained together. For example, if our class is:

```
class Fluent {
  constructor () { ... }
  first (top) {
    ...do something with top...
    return this
  }
  second (left, right) {
    ...do something with left and right...
  }
}
```

then we can write:

```
const f = new Fluent()
f.first('hello').second('and', 'goodbye')
```

or even

```
(new Fluent()).first('hello').second('and', 'goodbye')
```

Array's fluent interface lets us write expressions like `Array.filter(...).map(...)` that are usually more readable than assigning intermediate results to temporary variables.

If the original action given to our Pledge completes successfully, the Pledge gives us a value by calling the `resolve` callback. We pass this value to the first `then`, pass the result of that `then` to the second one, and so on. If any of them fail and throw an `exception`, we pass that exception to the error handler. Putting it all together, the whole class looks like this:

```
class Pledge {
  constructor (action) {
    this.actionCallbacks = []
    this.errorCallback = () => {}
  }
  action(this.onResolve.bind(this), this.onReject.bind(this))
}

then (thenHandler) {
  this.actionCallbacks.push(thenHandler)
  return this
}

catch (errorHandler) {
  this.errorCallback = errorHandler
  return this
}
```