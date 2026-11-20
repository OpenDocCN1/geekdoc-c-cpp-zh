# Function Expressions

Another way of defining a function literal is to create a function expression. This assigns an anonymous function to a variable:

```
const goodbye = function(){
console.log('Goodbye World!');
};
```

The function in this example is known as an anonymous function because it doesn't have a name; it is simply created, then assigned to the variable goodbye. Alternatively, we can create a named function expression instead:

```
const goodbye = function bye(){
console.log('Goodbye World!');
};
```

The name of this function is bye, and it has been assigned to the variable goodbye.

Notice also that the example ends with a semicolon. This finishes the assignment statement, whereas a normal function declaration ends in a block (there's no need for semicolons at the end of blocks).