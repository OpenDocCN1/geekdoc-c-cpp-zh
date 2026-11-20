```
function greet((greeting='Hello', name, age=18)) {
return '${greeting}! My name is ${name} and I am ${age}
~ years old.';
}
```

If we leave out the greeting argument it will be set to Hello, but the default values can also be overridden, as we do with the age value in the example below:

```
greet({ name: 'Lisa', age: 8 });
<< 'Hello! My name is Lisa and I am 8 years old.'
```

This technique is referred to as using **named parameters** and is often used when a function has a large amount of optional parameters.

# this

The keyword this refers to the object that it is within. It can be used inside methods to gain access to the object's properties.

To demonstrate using this, we'll create a dice object that has a sides property and a roll() method that returns a number between 1 and the number of sides.

Here's the code to create our dice object:

```
const dice = {
sides: 6,
roll() {
return Math.floor(this.sides * Math.random()) + 1;
}
}
```

This object has a sides property and a roll() method. Inside the roll() method we use this.sides to refer to the value of the object's sides property.