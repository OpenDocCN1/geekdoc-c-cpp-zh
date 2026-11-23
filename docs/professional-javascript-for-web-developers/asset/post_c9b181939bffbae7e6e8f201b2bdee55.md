
```
});
var btn = document.getElementById("my-btn");
EventUtil.addHandler(btn, "click", bind(handler.handleClick, handler));
```

FunctionBindingExample01.htm

In this example, the bind() function is used to create a function that can be passed into EventUtil.addHandler(), maintaining the context. The event object is also passed through to the function, as shown here:

![](img/aa3758c8bb399783ef1ddf650540c2c3_781_0.png)

```
var handler = {
    message: "Event handled",
    handleClick: function(event){
        alert(this.message + "." + event.type);
    }
};
```

```
var btn = document.getElementById("my-btn");
EventUtil.addHandler(btn, "click", bind(handler.handleClick, handler));
```

FunctionBindingExample01.htm

The handler.handleClick() method gets passed the event object as usual, since all arguments are passed through the bound function directly to it.

ECMAScript 5 introduced a native bind() method on all functions to make this process even easier. Instead of defining your own bind() function, you can call the method directly on the function itself. For example:

```
var handler = {
    message: "Event handled",
    handleClick: function(event){
        alert(this.message + "." + event.type);
    }
};
```

```
var btn = document.getElementById("my-btn");
EventUtil.addHandler(btn, "click", handler.handleClick.bind(handler));
```

FunctionBindingExample02.htm

The native bind() method works similarly to the one previously described in that you pass in the object that should be the value of this. The native bind() method is available in Internet Explorer 9+, Firefox 4+, and Chrome.

Bound functions are useful whenever a function pointer must be passed as a value and that function needs to be executed in a particular context. They are most commonly used for event handlers and with setTimeout() and setInterval(). However, bound functions have more overhead than regular functions — they require more memory and are slightly slower because of multiple function calls — so it’s best to use them only when necessary.

## Function Currying

A topic closely related to function binding is function currying, which creates functions that have one or more arguments already set (also called partial function application). The basic approach is the same as function binding; use a closure to return a new function. The difference with currying is that this new function also sets some arguments to be passed in when the function is called.

Consider the following example:

```
function add(num1, num2){
    return num1 + num2;
}

function curriedAdd(num2){
    return add(5, num2);
}

alert(add(2, 3)); //5
alert(curriedAdd(3)); //8
```

This code defines two functions: add() and curriedAdd(). The latter is essentially a version of add() that sets the first argument to 5 in all cases. Even though curriedAdd() is not technically a curried function, it demonstrates the concept quite well.

Curried functions are typically created dynamically by calling another function and passing in the function to curry and the arguments to supply. The following function is a generic way to create curried functions:

```
function curry(fn){
    var args = Array.prototype.slice.call(arguments, 1);
    return function(){
        var innerArgs = Array.prototype.slice.call(arguments),
            finalArgs = args.concat(innerArgs);
        return fn.apply(null, finalArgs);
    };
}
```

The curry() function’s primary job is to arrange the arguments of the returned function in the appropriate order. The first argument to curry() is the function that should be curried; all other arguments are the values to pass in. In order to get all arguments after the first one, the slice() method is called on the arguments object, and an argument of 1 is passed in, indicating that the returned array’s first item should be the second argument. The args array then contains arguments from the outer function. For the inner function, the innerArgs array is created to contain all of the arguments that were passed in (once again using slice()). With the arguments from the outer function and inner function now stored in arrays, you can use the `concat()` method to combine them into `finalArgs` and then pass the result into the function, using `apply()`. Note that this function doesn’t take context into account, so the call to `apply()` passes in `null` as the first argument. The `curry()` function can be used as follows:

```
function add(num1, num2){
    return num1 + num2;
}

var curriedAdd = curry(add, 5);
alert(curriedAdd(3)); //8
```

![](img/aa3758c8bb399783ef1ddf650540c2c3_783_0.png)

FunctionCurryingExample01.htm

In this example, a curried version of `add()` is created that has the first argument bound to 5. When `curriedAdd()` is called and 3 is passed in, the 3 becomes the second argument of `add()`, while the first is still 5, resulting in the sum of 8. You can also provide all function arguments, as shown in this example:

```
function add(num1, num2){
    return num1 + num2;
}

var curriedAdd = curry(add, 5, 12);
alert(curriedAdd()); //17
```

FunctionCurryingExample01.htm

Here, the curried `add()` function provides both arguments, so there’s no need to pass them in later. Function currying is often included as part of function binding, creating a more complex `bind()` function. For example:

```
function bind(fn, context){
    var args = Array.prototype.slice.call(arguments, 2);
    return function(){
        var innerArgs = Array.prototype.slice.call(arguments),
            finalArgs = args.concat(innerArgs);
        return fn.apply(context, finalArgs);
    };
};
```

FunctionCurryingExample02.htm

The major changes from the `curry()` function are the number of arguments passed into the function and how that affects the result of the code. Whereas `curry()` simply accepts a function to wrap, `bind()` accepts the function and a context object. That means the arguments for the bound function start at the third argument instead of the second, which changes the first call to `slice()`. The only other change is to pass in the context object to `apply()` on the third-to-last line. When bind() is used, it returns a function that is bound to the given context and may have some number of its arguments set already. This can be useful when you want to pass arguments into an event handler in addition to the event object, such as this.

```
var handler = {
    message: "Event handled",
    handleClick: function(name, event) {
        alert(this.message + ": " + name + ": " + event.type);
    }
};

var btn = document.getElementById("my-btn");
EventUtil.addHandler(btn, "click", bind(handler.handleClick, handler,
    "my-btn"));
```

In this updated example, the handler.handleClick() method accepts two arguments: the name of the element that you’re working with and the event object. The name is passed into the bind() function as the third argument and then gets passed through to handler.handleClick(), which also receives the event object.

The ECMAScript 5 bind() method also implements function currying. Just pass in the additional arguments after the value for this:

```
var handler = {
    message: "Event handled",
    handleClick: function(name, event) {
        alert(this.message + ": " + name + ": " + event.type);
    }
};

var btn = document.getElementById("my-btn");
EventUtil.addHandler(btn, "click", handler.handleClick.bind(handler, "my-btn"));
```

Curried and bound functions provide powerful dynamic function creation in JavaScript. The use of either bind() or curry() is determined by the requirement of a context object or the lack of one, respectively. They can both be used to create complex algorithms and functionality, although neither should be overused, because each function creates additional overhead.

## TAMPER-PROOF OBJECTS

One of the long-lamented downsides of JavaScript is its shared nature: every object can be modified by any code running in the same context. This can lead to developers accidentally overwriting each other’s code or, worse, overwriting a native object with incompatible changes. ECMAScript 5 sought to address this problem by allowing you to create tamper-proof objects.
