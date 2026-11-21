```
class Person {
  first_name: string;
  last_name: string;
  age: number;
}
```

# Methods

Methods are functions that run in context of an object. To call a method on an object, we first have to have an instance of that object.

> To instantiate a class, we use the `new` keyword. Use `new Person()` to create a new instance of the `Person` class, for example.

If we wanted to add a way to greet a `Person` using the class above, we would write something like:

```
class Person {
  first_name: string;
  last_name: string;
  age: number;
}

greet() {
  console.log("Hello", this.first_name);
}
```

Notice that we're able to access the `first_name` for this `Person` by using the `this` keyword and calling `this.first_name`.

When methods don't declare an explicit returning type and return a value, it's assumed they can return anything (any type). However, in this case we are returning `void`, since there's no explicit return statement.

> Note that a `void` value is also a valid `any` value.

In order to invoke the `greet` method, you would need to first have an instance of the `Person` class. Here's how we do that: