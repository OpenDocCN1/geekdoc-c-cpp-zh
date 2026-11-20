name are defined. For instance, defining myPerson.sayName() automatically cuts off access to person.sayName()):

```
```javascript
myPerson.sayName = function() {
    alert("Anonymous");
};
```
```

```
```javascript
myPerson.sayName(); // pops up "Anonymous"
person.sayName(); // pops up "Nicholas"
```
```

The Object.create() method allows you to specify a second argument, which is an object containing additional properties and methods to add to the new object. For example:

```
```javascript
var myPerson = Object.create(person, {
    name: {
        value: "Greg"
    }
});
```
```

```
```javascript
myPerson.sayName(); // pops up "Greg"
person.sayName(); // pops up "Nicholas"
```
```

In this example, myPerson is created with its own value for name, so calling sayName() displays "Greg" instead of "Nicholas."

Once a new object is created in this manner, you are completely free to modify the new object in whatever manner you see fit. After all, you are the owner of the new object, so you are free to add new methods, override existing methods, and even remove methods (or rather just prevent access to them) on your new object.

# Type-Based Inheritance

Type-based inheritance works in a similar manner to object-based inheritance, in that it relies on the prototype to inherit from an existing object. However, type-based inheritance works with constructor functions instead of objects, which means you need access to the constructor function of the object you want to inherit from. You saw an example of type-based inheritance earlier in this book:

```
```javascript
function MyError(message) {
    this.message = message;
}
```
```

```
```javascript
MyError.prototype = new Error();
```
```

In this example, the myError type inherits from Error, which is called the super type. It does so by assigning a new instance of Error to MyError.prototype. After that, every instance of MyError inherits its properties and methods from Error as well as now working with instanceof: