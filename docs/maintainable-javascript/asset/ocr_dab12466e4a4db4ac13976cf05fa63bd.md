```
if (condition) {
    return new Person("Nicholas");
} else {
    return null;
}
}
```

```
// Good
var person = getPerson();
if (person !== null) {
    doSomething();
}
```

```
// Bad: Testing against uninitialized variable
var person;
if (person !== null) {
    doSomething();
}
```

```
// Bad: Testing to see whether an argument was passed
function doSomething(arg1, arg2, arg3, arg4) {
    if (arg1 !== null) {
        doSomethingElse();
    }
}
```

The best way to think about null is as a placeholder for an object. These rules are not covered by any major style guide but are important for overall maintainability.

![](bbox=[0.17, 0.51, 0.25, 0.57])

A longer discussion around the pitfalls of null is found in Chapter 8.

# ## Undefined

The special value undefined is frequently confused with null. Part of the confusion is that null === undefined is true. However, these two values have two very different uses. Variables that are not initialized have an initial value of undefined, which essentially means the variable is waiting to have a real value. For example:

```
// Bad
var person;
console.log(person === undefined); //true
```

Despite this working, I recommend avoiding the use of undefined in code. This value is frequently confused with the typeof operator returning the string "undefined" for a value. In fact, the behavior is quite confusing, because typeof will return the string "undefined" both for variables whose value is undefined and for undeclared variables. Example: