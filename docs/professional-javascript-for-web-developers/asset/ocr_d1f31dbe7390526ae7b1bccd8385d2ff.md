The message can be any serializable value, though unlike XDM, all supporting browsers accept object arguments for `postMessage()` (Safari 4 was the last browser to support Web Workers and only support string messages). So you can feel free to pass data in as any sort of object, as in this example:

```
worker.postMessage({
    type: "command",
    message: "start"
});
```

Generally speaking, any values that can be serialized into JSON structures can also be passed using `postMessage()`. This means that, as with XDM, values are copied into workers rather than passed directly.

The worker communicates back to the page through two events; `message` and `error`. The `message` event behaves the same as in XDM, with data from the worker arriving through `event.data`. This data may also be any type of serializable value:

```
worker.onmessage = function(event) {
    var data = event.data;
    // do something with data
}
```

The `error` event is the way that the worker indicates it could not complete a given task. It fires when an error occurs during JavaScript execution inside of the worker. The `event` object for the `error` event has three properties: `file name`, which is the file name in which the error occurred; `lineno`, which is the line number of the error in that file; and `message`, which is the complete error message.

```
worker.onerror = function(event) {
    console.log("ERROR: " + event.filename + " (" + event.lineno + "): " + event.message);
};
```

It's a good idea to always provide an `onerror` event handler for Web Workers, even if it does nothing else but log an error. Otherwise, workers will silently fail when an error occurs.

You can completely stop a worker at any point in time by calling the `terminate()` method. Doing so means that the worker is stopped immediately and does not finish any remaining processing (`error` and `message` events are not fired).

```
worker.terminate(); // stop the worker immediately
```

# Worker Global Scope

The most important thing to understand about a Web Worker is that its JavaScript is executed in a completely different scope than code in the web page. There is a different global object and different objects and methods available inside of a Web Worker. Inside of a Web Worker, there is no access to the DOM and, indeed, no way to affect the appearance of a page in any way.