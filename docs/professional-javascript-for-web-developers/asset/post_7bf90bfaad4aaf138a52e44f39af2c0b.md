
The instanceof operator is also problematic in that it's difficult to use when multiple global scopes are present, such as when there are multiple frames. The classic example of this problem, as mentioned in Chapter 5, is attempting to identify an object as an array using the following code:

```
var isArray = value instanceof Array;
```

This code returns true only if value is an array and was created in the same global scope as the Array constructor. (Remember, Array is a property of window.) If value is an array from another frame, this code returns false.

Yet another problem with type detection comes when trying to determine if an object is a native implementation or a developer-defined one. This problem came to the forefront as browsers began to natively implement the JSON object. Since many were already using Douglas Crockford's JSON library, which defined a global JSON object, developers struggled to determine which object was present on the page.

The solution to all of these problems is the same. The native toString() method of Object can be called with any value to return a string in the format "[object NativeConstructorName]". Each object has an internal [[Class]] property that specifies the constructor name that is returned as part of this string. For example:

```
alert(Object.prototype.toString.call(value)); //"[object Array]"
```

Since the native constructor name for arrays is the same regardless of the global context in which it was created, using toString() returns a consistent value. This allows you to create a function such as:

```
function isArray(value){
    return Object.prototype.toString.call(value) == "[object Array]";
}
```

The same approach can be used to determine if a value is a native function or regular expression:

```
function isFunction(value){
    return Object.prototype.toString.call(value) == "[object Function]";
}

function isRegExp(value){
    return Object.prototype.toString.call(value) == "[object RegExp]";
}
```

Note that isFunction() will return false in Internet Explorer for any functions that are implemented as COM objects rather than native JavaScript functions (see Chapter 10 for further details).

This technique is also largely in use for identifying the native JS object. The toString() method of Object can't determine constructor names for nonnative constructors, so any objects that are instances of developer-defined constructors return "[object Object]". Several JavaScript libraries contain code similar to the following:

```
var isNativeJSON = window.JSON && Object.prototype.toString.call(JSON) == "[object JSON]";
```

Being able to discern the difference between native and nonnative JavaScript objects is very important in web development to ensure you know the available capabilities of an object. This technique can be used on any object to definitively make this determination.

> Keep in mind that it's possible to assign Object.prototype.toString() to a different value. The technique discussed in this section assumes that Object.prototype.toString() is the native version and has not been overwritten by a developer.

## Scope-Safe Constructors

Chapter 6 covered the definition and usage of constructors for defining custom objects. You'll recall that a constructor is simply a function that is called using the new operator. When used in this way, the object used inside the constructor points to the newly created object instance, as in this example:

```
function Person(name, age, job){
    this.name = name;
    this.age = age;
    this.job = job;
}

var person = new Person("Nicholas", 29, "Software Engineer");
```

ScopeSafeConstructorsExample01.htm

In this example, the Person constructor assigns three properties using the this object: name, age, and job. When used with the new operator, a new Person object is created, and the properties are assigned onto it. The problem occurs when the constructor is called without the new operator. Since the this object is bound at runtime, calling Person() directly maps this to the global object (window), resulting in accidental augmentation of the wrong object. For example:

```
var person = Person("Nicholas", 29, "Software Engineer");
alert(window.name);    //"Nicholas"
alert(window.age);     //29
alert(window.job);     //"Software Engineer"
```

ScopeSafeConstructorsExample01.htm

Here, the window object has been augmented with the three properties intended for a Person instance, because the constructor was called as a regular function, omitting the new operator. This issue occurs as a result of late binding of the this object, which was resolved to window in this case. Since the name property of window is used to identify link targets and frames, this accidental overwriting of the property could lead to other errors on the page. The solution is to create a scope-safe constructor.

Scope-safe constructors first check to ensure that the this object is an instance of the correct type before applying any changes. If not, then a new instance is created and returned. Consider this example:

![](img/aa3758c8bb399783ef1ddf650540c2c3_775_0.png)

```
function Person(name, age, job) {
    if (this instanceof Person) {
        this.name = name;
        this.age = age;
        this.job = job;
    } else {
        return new Person(name, age, job);
    }
}
```

```
var person1 = Person("Nicholas", 29, "Software Engineer");
alert(window.name); //"Nicholas"
alert(person1.name); //"Nicholas"

var person2 = new Person("Shelby", 34, "Ergonomist");
alert(person2.name); //"Shelby"
```

ScopeSafeConstructorsExample02.htm

The Person constructor in this code adds an if statement that checks to ensure that the this object is an instance of Person, which indicates that either the new operator was used or the constructor was called in the context of an existing Person instance. In either case, the object initialization continues as usual. If this is not an instance of Person, then the constructor is called again with the new operator and that value is returned. The result is that calling the Person constructor either with or without the new operator returns a new instance of Person, avoiding any accidental property setting on the global object.

There is a caveat to scope-safe constructors. By implementing this pattern, you are locking down the context in which the constructor can be called. If you’re using the constructor-stealing pattern of inheritance without also using prototype chaining, your inheritance may break. Here is an example:

```
function Polygon(sides) {
    if (this instanceof Polygon) {
        this.sides = sides;
        this.getArea = function() {
            return 0;
        };
    } else {
        return new Polygon(sides);
    }
}
```

```
function Rectangle(width, height) {
    Polygon.call(this, 2);
    this.width = width;
    this.height = height;
    this.getArea = function() {
        return this.width * this.height;
    };
}
```

```
var rect = new Rectangle(5, 10);
alert(rect.sides); //undefined
```

In this code, the Polygon constructor is scope-safe, whereas the Rectangle constructor is not. When a new instance of Rectangle is created, it should inherit the sides property from Polygon through the use of Polygon.call( ). However, since the Polygon constructor is scope-safe, the this object is not an instance of Polygon, so a new Polygon object is created and returned. The this object in the Rectangle constructor is not augmented, and the value returned from Polygon.call( ) is not used, so there is no sides property on the Rectangle instance.

This issue resolves itself if prototype chaining or parasitic combination is used with constructor stealing. Consider the following example:

![](img/aa3758c8bb399783ef1ddf650540c2c3_776_0.png)

```
function Polygon(sides){
  if (this instanceof Polygon) {
    this.sides = sides;
    this.getArea = function(){
      return 0;
    };
  } else {
    return new Polygon(sides);
  }
}
function Rectangle(width, height){
  Polygon.call(this, 2);
  this.width = width;
  this.height = height;
  this.getArea = function(){
    return this.width * this.height;
  };
}
Rectangle.prototype = new Polygon();
var rect = new Rectangle(5, 10);
alert(rect.sides); //2
```

In this rewritten code, an instance of Rectangle is also an instance of Polygon, so Polygon.call() works as it should, ultimately adding a sides property to the Rectangle instance.

Scope-safe constructors are helpful in environments where multiple developers are writing JavaScript code to run on the same page. In that context, accidental changes to the global object may result in errors that are often difficult to track down. Scope-safe constructors are recommended as a best practice unless you're implementing inheritance based solely on constructor stealing.
