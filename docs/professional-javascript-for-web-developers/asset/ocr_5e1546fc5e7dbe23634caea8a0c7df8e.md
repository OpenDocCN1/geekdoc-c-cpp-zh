default properties and methods. ECMAScript provides a number of native reference types, such as Object, to help developers with common computing tasks.

# THE OBJECT TYPE

Up to this point, most of the reference-value examples have used the Object type, which is one of the most often-used types in ECMAScript. Although instances of Object don’t have much functionality, they are ideally suited to storing and transmitting data around an application.

There are two ways to explicitly create an instance of Object. The first is to use the new operator with the Object constructor like this:

![](bbox=[0.053, 0.33, 0.095, 0.375])

```
var person = new Object();
person.name = "Nicholas";
person.age = 29;
```

ObjectTypeExample01.htm

The other way is to use object literal notation. Object literal notation is a shorthand form of object definition designed to simplify creating an object with numerous properties. For example, the following defines the same person object from the previous example using object literal notation:

```
var person = {
    name : "Nicholas",
    age : 29
};
```

ObjectTypeExample02.htm

In this example, the left curly brace ({) signifies the beginning of an object literal, because it occurs in an expression context. An expression context in ECMAScript is a context in which a value (expression) is expected. Assignment operators indicate that a value is expected next, so the left curly brace indicates the beginning of an expression. The same curly brace, when appearing in a statement context, such as follows an if statement condition, indicates the beginning of a block statement.

Next, the name property is specified, followed by a colon, followed by the property’s value. A comma is used to separate properties in an object literal, so there’s a comma after the string "Nicholas" but not after the value 29, because age is the last property in the object. Including a comma after the last property causes an error in Internet Explorer 7 and earlier and Opera.

Property names can also be specified as strings or numbers when using object literal notation, such as in this example:

```
var person = {
    "name" : "Nicholas",
    "age" : 29,
    5 : true
};
```