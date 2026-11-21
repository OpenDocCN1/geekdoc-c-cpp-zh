To accept a variable number of arguments on our version of the console.log method, we are using ES6 and TypeScript's Rest parameters^138.

This operator, represented by an ellipsis, like ...theArgs as our function argument. In a nutshell it indicates that we're going to capture all the remaining arguments from that point on. If we had something like (a, b, ...theArgs) and called func(1, 2, 3, 4, 5), a would be 1, b would be 2 and theArgs would have [3, 4, 5].

You can play with it yourself if you have a recent version of Node.js^139 installed:

```
$ node --harmony > var test = (a, b, ...theArgs) => console.log({a:'a',b:'b',theArgs:theArgs}); undefined > test(1,2,3,4,5); a = 1 b = 2 theArgs = [3, 4, 5]
```

So instead of writing it to the console itself, we'll be storing them on an array. If the code under test calls console.log three times:

```
console.log("First message", "is", 123);
console.log("Second message");
console.log("Third message");
```

We expect the _logs field to have an array of ['First message is 123', 'Second message', 'Third message'].

# Installing the ConsoleSpy

To use our spy in our test we start by declaring two variables: originalConsole will keep a reference to the original console instance, and fakeConsole that will hold the mocked version of the console. We also declare a few variables that will be helpful in testing our input and form elements.