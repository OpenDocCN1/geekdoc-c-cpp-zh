# Module Loader

Terms defined: absolute path, alias, circular dependency, closure, directed graph, encapsulate, immediately-invoked function expression, inner function, Least Recently Used cache, namespace, plug-in architecture.

Chapter 12 showed how to use `eval` to load code dynamically. We can use this to build our own version of JavaScript's `require` function. Our function will take the name of a source file as an argument and return whatever that file exports. The key requirement for such a function is to avoid accidentally overwriting things: if we just `eval` some code and it happens to assign to a variable called `x`, anything called `x` already in our program might be overwritten. We therefore need a way to **encapsulate** the contents of what we're loading. Our approach is based on [Casciano2020], which contains a lot of other useful information as well.

# 13.1 How can we implement namespaces?

A **namespace** is a collection of names in a program that are isolated from other namespaces. Most modern languages provide namespaces as a built-in feature so that programmers don't accidentally step on each other's toes. JavaScript doesn't, so we have to implement them ourselves.

We can do this using **closures**. Every function is a namespace: variables defined inside the function are distinct from variables defined outside it (Figure 13.1). If we create the variables we want to manage inside a function, then define another function inside the first and return that **inner function**, that inner function will be the only thing with references to those variables.

```
const outer = (amount) => {
    const inner = (value) => {
        return value + amount
    }
}

const adder = outer(5)
adder(10)
```

![](bbox=[0.465, 0.655, 0.755, 0.715])

Figure 13.1: Using closures to create private variables.

For example, let's create a function that always appends the same string to its argument:

```
const createAppender = (suffix) => {
    const appender = (text) => {
        return text + suffix
    }
    return appender
}
```