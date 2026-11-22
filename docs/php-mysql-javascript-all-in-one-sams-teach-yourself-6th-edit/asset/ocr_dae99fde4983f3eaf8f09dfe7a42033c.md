![](bbox=[0.078, 0.136, 0.666, 0.482])

FIGURE 8.3
Displaying the output of the business card example.

# Extending Built-in Objects

JavaScript includes a feature that enables you to extend the definitions of built-in objects. For example, if you think the String object doesn’t quite fit your needs, you can extend it by adding a new property or method. This might be very useful if you are creating a large script that uses many strings and manipulates those strings in unique ways, but you should use this sparingly and only if you have a really good reason.

You can add both properties and methods to an existing object by using the prototype keyword. (A prototype is another name for an object’s definition, or constructor function.) The prototype keyword enables you to change the definition of an object outside its constructor function.

As an example, let’s add a method to the String object definition. You will create a method called heading, which converts a string into an HTML heading. The following statement defines a string called myTitle:

```
var myTitle = "Fred's Home Page";
```