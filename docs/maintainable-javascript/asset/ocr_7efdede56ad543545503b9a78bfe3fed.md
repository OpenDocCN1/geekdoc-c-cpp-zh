```
// If you must test for null, this is the way to do it
var element = document.getElementById("my-div");
if (element !== null) {
    element.className = "found";
}
```

It is entirely possible for document.getElementById() to return null if the given DOM element isn't found. The method will return either null or an element. Because null is one of the expected outcomes, it's okay to test for it using ==

Running typeof null returns "object," making this an inefficient way to test for null values. If you must test for null, use the identically equal operator (===) or the not identically equal (!==) operator.

# # Detecting Reference Values

Reference values are also known as objects. In JavaScript, any value that isn't a primitive is definitely a reference. There are several built-in reference types such as Object, Array, Date, and Error, just to name a few. The typeof operator is of little use for reference values, because it returns "object" for any type of object:

```
console.log(typeof {});         // "object"
console.log(typeof []);         // "object"
console.log(typeof new Date()); // "object"
console.log(typeof new RegExp()); // "object"
```

Another downside to using typeof for objects is that typeof returns "object" for null values as well:

```
console.log(typeof null); // "object"
```

This quirk, which has been recognized as a serious bug in the specification, prevents accurate detection of null using typeof.

The instanceof operator is the best way to detect values of a particular reference type. Basic syntax for instanceof is:

```
value instanceof constructor
```

Here are some examples:

```
// detect a Date
if (value instanceof Date) {
    console.log(value.getFullYear());
}
```

```
// detect a RegExp
if (value instanceof RegExp) {
    if (value.test("anotherValue")) {
        console.log("Matches");
    }
}
```