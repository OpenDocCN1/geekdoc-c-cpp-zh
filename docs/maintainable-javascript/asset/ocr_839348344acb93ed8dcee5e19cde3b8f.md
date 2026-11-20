```
// detect an Error
if (value instanceof Error) {
    throw value;
}
```

An interesting feature of `instanceof` is that it not only checks the constructor used to create the object but also checks the prototype chain. The prototype chain contains information about the inheritance pattern used to define the object. For instance, every object inherits from `Object` by default, so every object returns true for `value instanceof Object`. For example:

```
var now = new Date();

console.log(now instanceof Object); // true
console.log(now instanceof Date); // true
```

Due to this behavior, it's typically not good enough to use `value instanceof Object` when you're expecting a particular type of object.

The `instanceof` operator also works with custom types that you've defined for yourself. For instance:

```
function Person(name) {
    this.name = name;
}
```

```
var me = new Person("Nicholas");

console.log(me instanceof Object); // true
console.log(me instanceof Person); // true
```

This example creates a custom `Person` type. The `me` variable is an instance of `Person`, so `me instanceof Person` is true. As mentioned previously, all objects are also considered instances of `Object`, so `me instanceof Object` is also true.

The `instanceof` operator is the only good way to detect custom types in JavaScript. It's also good to use for almost all built-in JavaScript types. There is, however, one serious limitation.

Suppose that an object from one browser frame (frame A) is passed into another (frame B). Both frames have the constructor function `Person` defined. If the object from frame A is an instance of `Person` in frame A, then the following rules apply:

```
// true
frameAPersonInstance instanceof frameAPerson

// false
frameAPersonInstance instanceof frameBPerson
```

Because each frame has its own copy of `Person`, it is considered an instance of only that frame's copy of `Person`, even though the two definitions may be identical.