This is the major difference between the two ways of defining function literals and it may influence your decision regarding which one to use. Some people like that using function expressions means you're required to define all functions and assign them to variables prior to using them.

Hoisting can be a tricky concept to get your head around initially – you can read more about it on SitePoint².

# Callbacks

Remember at the start of this chapter when we said that functions in JavaScript are first-class objects, so they behave in just the same way as every other object? This means that functions can also be given as a parameter to another function. A function that is passed as an argument to another is known as a callback.

Here's a basic example of a function called sing(), which accepts the name of a song:

```
function sing(song) {
console.log( 'I'm singing along to ${song}' );
}

sing( 'Let It Go' )
<< 'I'm singing along to Let It Go'
```

We can make the sing() function more flexible by adding a callback parameter:

```
function sing(song,callback) {
console.log( 'I'm singing along to ${song}.' );
callback();
}
```

The callback is provided as a parameter, then invoked inside the body of the function.