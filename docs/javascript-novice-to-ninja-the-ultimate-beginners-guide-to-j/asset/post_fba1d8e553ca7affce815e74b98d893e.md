
An alternative way to avoid causing problems is to use `extends` to subclass a built class and create your own class. For example, you could create your own array class by extending the built in array class, like so:

```
class myArray extends Array {
constructor(...args){
super(...args);
}
delete(i) {
return this.splice(i,1);
}
}
```

To create one of your new array objects, use the new keyword:

```
const list = new myArray(1,2,3);
<< myArray [ 1,2,3 ]
```

Now we can check that our delete() method works:

```
list.delete(1);
myArray [ 2 ]
list
<< myArray [ 1, 3 ]
```

An obvious problem with this is that you would have to use this more unwieldy syntax instead of array literals, although it has the advantage of not interfering with the built-in array class at all.

## Property Attributes and Descriptors

We've already seen that all objects are collections of key-value paired properties. It turns out that each property has a number of attributes that provide information about the property. These attributes are stored in a property descriptor, which is an object that contains values of each attribute.

All object properties have the following attributes stored in a property descriptor:

- value — This is the value of the property and is undefined by default
- writable — This boolean value shows whether a property can be changed or not, and is false by default
- enumerable — this boolean value shows whether a property will show up when the object is displayed in a for in loop, and is false by default
- configurable — this boolean value shows whether you can delete a property or change any of its attributes, and is false by default.

So far, we've just set properties by assignment, which only allows you to set the value attribute of the property. It's also possible to set each of the property attributes by using a property descriptor. For example, consider the following object, which has the single property of name:

```
const me = { name: 'DAZ' };
```

The property descriptor for the name property might look like this:

```
{ value: 'DAZ', writable: true, enumerable: true,
configurable: true }
```

We've already seen how to add more properties by assignment:

```
me.age = 21;
<< 21
```

The disadvantage with this is that it can only be used to set the value attribute of the property. In this case the value attribute of the age property has been set (rather optimistically) as 21. But it's not possible to set the writable, enumerable, and configurable attributes in this manner. These will be set as true when an assignment is made. Note that these are the exact opposite of the default values for those attributes.

## Getting and Setting Property Descriptors

The Object() constructor function has a number of methods for getting and defining property descriptors. We can see these values using the Object.getOwnPropertyDescriptor() method:

```
Object.getOwnPropertyDescriptor(me, 'name');
<< { value: 'DAZ',
writable: true,
enumerable: true,
configurable: true }
```

Instead of using assignment, we can add properties to an object using the Object.defineProperty() method. This provides more fine-grained control when adding new properties, as it allows each attribute to be set. The first argument is the object to which you want to add the property, followed by a property descriptor containing the attributes you want to set. Any attributes left out will take the default values:

```
Object.defineProperty(me, 'eyeColor', { value: 'blue',
writable: false, enumerable: true });
<< { name: 'DAZ', age: 21, eyeColor: 'blue' }
```

As you can see, the object is returned with the new property added. The example above has created a property called eyeColor that is effectively read-only (because the writable attribute was set to false). If we try to change it by assignment, it will look as if it has changed:

```
me.eyeColor = 'purple'
<< 'purple'
```

But in reality, it isn't:

```
me.eyeColor
<< 'blue'
```

## Getters and Setters

An object property descriptor can have get() and set() methods instead of a value attribute. All objects must have one or the other, they can't have both. The get() and set() methods can be used to control how a property is set using assignment and the value that is returned when a property is queried.

They are particularly useful if a property relies on the value of another property.

For example, if we add age and retirementAge properties to the me object, we can then create a yearsToRetirement property that depends on these properties:

```
me.age = 21;
me.retirementAge = 65;

Object.defineProperty(me, 'yearsToRetirement', {
get() {
if(this.age > this.retirementAge) { return 0; }
else { return this.retirementAge - this.age; }
},
set(value) {
this.age = this.retirementAge - value;
return value;
}
});
```

The getter bases the yearsToRetirement property on the age and retirementAge properties, so returns the relevant value when queried:

```
me.yearsToRetirement
<< 44
```

The setter also allows the age to be changed by setting the yearsToRetirement property:

```
me.yearsToRetirement = 10;
<< 10

me.age
<< 55
```

These getter and setter methods allow much more fine-grained control over how assignment works. It also means we can change the way assignment works, and use the get() method to return anything we like, regardless of what value was set using assignment. For example, we could change the property to the following in a bid to stay forever young:

```
Object.defineProperty(me, 'age', {
  get() {
    return 21;
  },
  set(value) {
    return value;
  }
});
```

If we test this out, we can see that querying the property always returns 21, despite it appearing to be assigned to different values:

```
me.age = 30;
<< 30
me.age
<< 21
```

The get and set property descriptors are particularly useful for controlling the getting and setting of properties in classes.

The next example shows how we can create a Dice class that uses a get function that will return a description of the number of sides, rather than just the actual number, and a set function that prohibits a non-positive number of sides to be set:

```
class Dice {
constructor(sides=6){
Object.defineProperty(this, 'sides', {
get() {
return 'This dice has ${sides} sides';
},
set(value) {
if(value > 0) {
sides = value;
return sides;
} else {
throw new Error('The number of sides must be positive');
}
}
});
this.roll = function() {
return Math.floor(sides * Math.random() + 1)
}
}
}
```

The number of sides can now be assigned in the usual way, but it will act a little differently:

```
const yellowDice = new Dice;
yellowDice.sides
<< "This dice has 6 sides"
yellowDice.sides = 10;
<< 10
yellowDice.sides
<< "This dice has 10 sides"
yellowDice.sides = 0;
<< Error: "The number of sides must be positive"
```

These getter and setter methods give you much more power in controlling the way property assignment works. However, they should be used sparingly and with care, as changing the expected behavior of an assignment has the potential to cause a lot of confusion.

## Creating Objects from Other Objects

It's possible to avoid using classes altogether, and create new objects based on another object that acts as a blueprint or prototype instead.

The Object() constructor function has a method called create that can be used to create a new object that is an exact copy of the object that is provided as an argument. The object that is provided as the argument acts as the prototype for the new object.

For example, we can create a Human object that will form the basis for other Human objects. This is simply created as an object literal:

```
const Human = {
  arms: 2,
  legs: 2,
  walk() { console.log('Walking'); }
}
```

This will act as the prototype for all other Human objects. Its name is capitalized as it acts in a similar way to a class in class-based programming languages, and it's only used to create Human objects. It should follow the same rules for prototypes that we saw earlier — it will contain all the methods that Human objects have, as well as any properties that won't change very often. In this case, the properties are arms and legs, and the method is walk().

We can create an instance of Human using the Object.create() method:

```
const lois = Object.create(Human);
```

This will create a new object that inherits all the properties and methods from the Human object:

```
lois.arms
<< 2

lois.legs
<< 2

lois.walk()
<< Walking
```

This is because the Human object is the prototype of the lois object:

```
Human.isPrototypeOf(lois);
<< true
```
