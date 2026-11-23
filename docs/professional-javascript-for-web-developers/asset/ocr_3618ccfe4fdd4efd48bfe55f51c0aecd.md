| METHOD | DESCRIPTION |
|---|---|
| Math.asin(x) | Returns the arc sine of x |
| Math.atan(x) | Returns the arc tangent of x |
| Math.atan2(y, x) | Returns the arc tangent of y/x |
| Math.cos(x) | Returns the cosine of x |
| Math.sin(x) | Returns the sine of x |
| Math.tan(x) | Returns the tangent of x |

Even though these methods are defined by ECMA-262, the results are implementation-dependent for those dealing with sines, cosines, and tangents, because you can calculate each value in many different ways. Consequently, the precision of the results may vary from one implementation to another.

# SUMMARY

Objects in JavaScript are called reference values, and several built-in reference types can be used to create specific types of objects, as follows:

+   - Reference types are similar to classes in traditional object-oriented programming but are implemented differently.
+   - The Object type is the base from which all other reference types inherit basic behavior.
+   - The Array type represents an ordered list of values and provides functionality for manipulating and converting the values.
+   - The Date type provides information about dates and times, including the current date and time and calculations.
+   - The RegExp type is an interface for regular-expression support in ECMAScript, providing most basic and some advanced regular-expression functionality.

One of the unique aspects of JavaScript is that functions are actually instances of the Function type, meaning functions are objects. Because functions are objects, functions have methods that can be used to augment how they behave.

Because of the existence of primitive wrapper types, primitive values in JavaScript can be accessed as if they were objects. There are these three primitive wrapper types: Boolean, Number, and String.

They all have the following characteristics:

+   - Each of the wrapper types maps to the primitive type of the same name.