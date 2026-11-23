```
i, len;

for (i=0, len=versions.length; i < len; i++) {
    try {
        new ActiveXObject(versions[i]);
        arguments.callee.activeXString = versions[i];
        break;
    } catch (ex) {
        //skip
    }
}

return new ActiveXObject(arguments.callee.activeXString);
} else {
    return function() {
        throw new Error("No XHR object available.");
    };
}
})();
```

LazyLoadingExample02.htm

The approach used in this example is to create an anonymous, self-executing function that determines which of the different function implementations should be used. Note that the logic is exactly the same. The only things that have changed are the first line (using `var` to define the function), the addition of the self-executing anonymous function, and that each branch now returns the correct function definition so that it gets assigned to `createXHR()` immediately.

Lazy loading functions have an advantage in that you pay a performance penalty just once for forking the code. Which pattern is right for you is up to your unique requirements, but both patterns offer the advantage of ensuring that unnecessary code isn't being executed all the time.

# Function Binding

An advanced technique that has become increasingly popular is *function binding*. Function binding involves creating a function that calls another function with a specific `this` value and with specific arguments. This technique is often used in conjunction with callbacks and event handlers to preserve code execution context while passing functions around as variables. Consider the following example:

```
var handler = {
    message: "Event handled",

    handleClick: function(event) {
        alert(this.message);
    }
};

var btn = document.getElementById("my-btn");
EventUtil.addHandler(btn, "click", handler.handleClick);
```