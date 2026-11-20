At this point, both a and b will have a value of 1, but if the value of b is changed, it won't affect the value of a:

```
b = 2;
// check the value of a hasn't changed
a
<< 1
```

# Objects as Parameters to Functions

An object literal can be passed as a parameter to a function. This is useful when there are a large number of parameters, as it allows the arguments to be provided by name and in any order. This means you don't have to remember the order to enter them when invoking a function.

The following example shows how this can be done using a function called greet(). This accepts three parameters:

```
function greet({greeting,name,age}) {
  return `${greeting}! My name is ${name} and I am ${age}
  years old.`;
}
```

Here's an example of how the function can be used. Notice how the order of the properties in the argument object differs from the order they are listed in the object provided as a parameter to the function:

```
greet({ greeting: 'What's up dude', age: 10, name: 'Bart'
});
<< 'What's up dude! My name is Bart and I am 10 years
old.'
```

We can provide default values for some of the parameters using assignment, as we saw in the last chapter. In the following example, the greeting and age parameters now have default values, but the name parameter still has to be provided as an argument, otherwise it will be set as undefined: