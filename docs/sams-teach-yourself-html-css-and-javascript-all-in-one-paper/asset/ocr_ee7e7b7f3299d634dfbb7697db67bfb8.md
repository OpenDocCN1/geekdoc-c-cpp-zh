# Creating Objects

When you created an array in the previous chapter, you used the following JavaScript statement:

```
scores = new Array(4);
```

The new keyword tells the JavaScript interpreter to use a function—in this case, the built-in Array function—to create an object. You’ll create a function for a custom object later in this chapter.

# Object Properties and Values

Each object has one or more properties—essentially, variables that will be stored within the object. For example, in Chapter 15, you learned that the location.href property gives you the URL of the current document. The href property is one of the properties of the Location object in the DOM.

You’ve also used the length property of String objects, as in the following example from the previous chapter:

```
test = "This is a test.";
document.write(test.length);
```

Like variables, each object property has a value. To read a property’s value, you simply include the object name and property name, separated by a period, in any expression, as in test.length previously. You can change a property’s value using the = operator, just like a variable. The following example sends the browser to a new URL by changing the location.href property:

```
location.href="http://www.google.com/";
```

> NOTE
> An object can also be a property of another object. This is referred to as a child object.

# Understanding Methods

Along with properties, each object can have one or more methods. These are functions that work with the object’s data. For example, the following JavaScript statement reloads the current document, as you learned in Chapter 15:

```
location.reload();
```

When you use reload(), you’re using a method of the location object. Like normal functions, methods can accept arguments in parentheses and can return values.