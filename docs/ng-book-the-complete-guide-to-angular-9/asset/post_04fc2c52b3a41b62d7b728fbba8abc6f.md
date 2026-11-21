
This is one small example, but already we can see that by using types it can save us from a lot of bugs down the road.

So now that we know how to use types, how can we know what types are available to use? Let's look at the list of built-in types, and then we'll figure out how to create our own.

## Trying it out with a REPL

To play with the examples in this chapter, let's install a nice little utility called TSUN13 (TypeScript Upgraded Node):

```
$ npm install -g tsun
```

Now start tsun:

```
$ tsun
TSUN : TypeScript Upgraded Node
type in TypeScript expression to evaluate
type :help for commands in repl
>
```

That little > is the prompt indicating that TSUN is ready to take in commands.

In most of the examples below, you can copy and paste into this terminal and follow along.

## Built-in types

### String

A string holds text and is declared using the string type:

```
var fullName: string = 'Nate Murray';
```

### Number

A number is any type of numeric value. In TypeScript, all numbers are represented as floating point. The type for numbers is number:

```
var age: number = 36;
```

### Boolean

The boolean holds either true or false as the value.

```
var married: boolean = true;
```

### Array

Arrays are declared with the Array type. However, because an Array is a collection, we also need to specify the type of the objects in the Array.

We specify the type of the items in the array with either the `Array<type>` or `type[]` notations:

```
var jobs: Array<string> = ['IBM', 'Microsoft', 'Google'];
var jobs: string[] = ['Apple', 'Dell', 'HP'];
```

Or similarly with a number:

```
var chickens: Array<number> = [1, 2, 3];
var chickens: number[] = [4, 5, 6];
```

### Enums

Enums work by naming numeric values. For instance, if we wanted to have a fixed list of roles a person may have we could write this:

```
1 enum Role {Employee, Manager, Admin};
2 var role: Role = Role.Employee;
```

The default initial value for an enum is 0, though you can set the starting enum number like this:

```
1 enum Role {Employee = 3, Manager, Admin};
2 var role: Role = Role.Employee;
```

In the code above, instead of Employee being 0, Employee is 3. The value of the enum increments from there; which means Manager is 4 and Admin is 5, and we can even set individual values:

```
1 enum Role {Employee = 3, Manager = 5, Admin = 7};
2 var role: Role = Role.Employee;
```

You can also look up the name of a given enum by using its value:

```
1 enum Role {Employee, Manager, Admin};
2 console.log('Roles: ', Role[0], ',', Role[1], 'and', Role[2]);
```

### Any

any is the default type if we omit typing for a given variable. Having a variable of type any allows it to receive any kind of value:

```
1 var something: any = 'as string';
2 something = 1;
3 something = [1, 2, 3];
```

### Void

Using void means there's no type expected. This is usually in functions with no return value:

```
function setName(name: string): void {
  this.fullName = name;
}
```

## Classes

In JavaScript ES5 object oriented programming was accomplished by using prototype-based objects. This model doesn't use classes, but instead relies on prototypes.

A number of good practices have been adopted by the JavaScript community to compensate the lack of classes. A good summary of those good practices can be found in Mozilla Developer Network's JavaScript Guide34, and you can find a good overview on the Introduction to Object-Oriented JavaScript35 page.

However, in ES6 we finally have built-in classes in JavaScript.

To define a class we use the new class keyword and give our class a name and a body:

```
class Vehicle {
}
```

Classes may have properties, methods, and constructors.

### Properties

Properties define data attached to an instance of a class. For example, a class named Person might have properties like first_name, last_name and age.

Each property in a class can optionally have a type. For example, we could say that the first_name and last_name properties are strings and the age property is a number.

The declaration for a Person class that looks like this:

```
class Person {
  first_name: string;
  last_name: string;
  age: number;
}
```

### Methods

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

```
// declare a variable of type Person
var p: Person;

// instantiate a new Person instance
p = new Person();

// give it a first_name
p.first_name = 'Felipe';

// call the greet method
p.greet();
```

> > You can declare a variable and instantiate a class on the same line if you want:
> 
> `var p: Person = new Person();`

Say we want to have a method on the Person class that returns a value. For instance, to know the age of a Person in a number of years from now, we could write:

```
class Person {
  first_name: string;
  last_name: string;
  age: number;

  greet() {
    console.log("Hello", this.first_name);
  }

  ageInYears(years: number): number {
    return this.age + years;
  }
}
```

```
// instantiate a new Person instance
var p: Person = new Person();
// set initial age
p.age = 6;
// how old will he be in 12 years?
p.ageInYears(12);
// -> 18
```

### Constructors

A constructor is a special method that is executed when a new instance of the class is being created. Usually, the constructor is where you perform any initial setup for new objects.

Constructor methods must be named constructor. They can optionally take parameters but they can't return any values, since they are called when the class is being instantiated (i.e. an instance of the class is being created, no other value can be returned).

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_112_0.png)

In order to instantiate a class we call the class constructor method by using the class name: new ClassName().

When a class has no constructor defined explicitly one will be created automatically:

```
1 class Vehicle {
2 }
3 var v = new Vehicle();
```

It is the same as:

```
class Vehicle {
constructor() {
}
}
var v = new Vehicle();
```

In TypeScript you can have only **one constructor per class**.
That is a departure from ES6 which allows one class to have more than one constructor as long as they have a different number of parameters.

Constructors can take parameters when we want to parameterize our new instance creation.

For example, we can change Person to have a constructor that initializes our data:

```
class Person {
first_name: string;
last_name: string;
age: number;

constructor(first_name: string, last_name: string, age: number) {
this.first_name = first_name;
this.last_name = last_name;
this.age = age;
}

greet() {
console.log("Hello", this.first_name);
}

ageInYears(years: number): number {
return this.age + years;
}
}
```

It makes our previous example a little easier to write:

```typescript
var p: Person = new Person('Felipe', 'Coury', 36);
p.greet();
```

This way the person's names and age are set for us when the object is created.

### Inheritance

Another important aspect of object oriented programming is inheritance. Inheritance is a way to indicate that a class receives behavior from a parent class. Then we can override, modify or augment those behaviors on the new class.

> > If you want to have a deeper understanding of how inheritance used to work in ES5, take a look at the Mozilla Developer Network article about it: [Inheritance and the prototype chain](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Inheritance_and_the_prototype_chain).

TypeScript fully supports inheritance and, unlike ES5, it's built into the core language. Inheritance is achieved through the extends keyword.

To illustrate, let's say we've created a Report class:

```typescript
class Report {
    data: Array<string>;
    constructor(data: Array<string>) {
        this.data = data;
    }
    run() {
        this.data.forEach(function(line) { console.log(line); });
    }
}
```

This report has a property data which is an Array of strings. When we call run we loop over each element of data and print them out using console.log

> > .forEach is a method on Array that accepts a function as an argument and calls that function for each element in the Array.
