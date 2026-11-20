This results in an error being thrown if a floating point decimal number is provided as an argument, because the length of an array must be an integer:

```
new Array(2.5);
<< RangeError: Invalid array length
```

This behavior is another reason why it's recommended to always use literals to create arrays.

# ES6 Class Declarations

Before ES6, constructor functions were the only way of achieving class-like behavior in JavaScript.

ES6 introduced the new class declaration syntax that does exactly the same thing as a constructor function, but looks much similar to writing a class in a class-based programming language. Here is the dice example again, using a class declaration:

```
class Dice {
 constructor(sides=6) {
 this.sides = sides;
 }

 roll() {
 return Math.floor(this.sides * Math.random() + 1)
 }
}
```

# Capitalizing Constructor Functions

By convention, the names of constructor functions or class declarations are capitalized, which is the convention used for classes in class-based programming languages.

To create an instance of the Dice class, the new operator is again used: