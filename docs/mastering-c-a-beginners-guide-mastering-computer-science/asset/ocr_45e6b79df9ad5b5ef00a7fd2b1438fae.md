```
Thread.Sleep(10000);
return x+y;
}
}
```

# Asynchronous Functions with Callbacks

In the previous example, you reviewed that arguments are passed to the function, but there are also additional parameters set to null. These arguments are:

+   - Callback function that will be called when the function finishes.
+   - Some objects that will be passed to the callback function.

This way, you do not need to explicitly check if the function was executed – just pass the callback function that will be called when the function finishes execution. An example of the call with callback is shown in the following code:⁸

```
Func<int, int, int> f = Class.SlowFunction;
//Start execution
f.BeginInvoke(5, 3, async => {
    string
    arguments = (string)async.AsyncState,
    var ar = (AsyncResult)async;
    var fn = (Func<int, int, int>)ar.AsyncDelegate;
```

⁸ https://howto2code.com/2016/12/14/functional-programming-in-csharp/, howto2code