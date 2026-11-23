+   - requestStart — When the browser starts requesting the page.
+   - responseStart — When the browser receives the first byte from the page.
+   - responseEnd — When the browser has received all of the page.
+   - domLoading — When document.readyState changed to "loading".
+   - domInteractive — When document.readyState changed to "interactive".
+   - domContentLoadedEventStart — When the DOMContentLoaded event is about to fire.
+   - domContentLoadedEventEnd — When the DOMContentLoaded event has fired and executed all event handlers.
+   - domComplete — When document.readyState changed to "complete".
+   - loadEventStart — When the load event is just about to fire.
+   - loadEventEnd — When the load event has fired and all event handlers have executed.

Using the difference between various times can give you a good idea about how a page is being loaded into the browser and where the potential bottlenecks are hiding. For an excellent example of the Web Timing API, visit http://webtimingdemo.appspot.com/.

The Web Timing API is supported in Internet Explorer 10+ and Chrome.

# WEB WORKERS

As web applications continue to increase in complexity, the need to do complex calculations has also increased. Long-running JavaScript processes cause the browser to freeze the user interface, which can be experienced as a “frozen” screen to the user. Web Workers solve this problem by executing JavaScript behind the scenes. Browsers may choose to implement Web Workers in any number of ways, including threads, background processes, and processes run on other processor cores. The actual implementation details aren’t as important as the freedom to run JavaScript without negatively affecting the user interface.

Web Workers are currently supported in Internet Explorer 10+, Firefox 3.5+, Safari 4+, Opera 10.6+, Chrome, and Safari for iOS 5.

# Using a Worker

You can create a new Web Worker by instantiating a Worker object and passing in the file name containing JavaScript that the worker should execute. For example:

```
var worker = new Worker("stufftodo.js");
```

This line of code causes the browser to download stufftodo.js but the worker doesn’t actually start until it receives a message. You pass a message to the worker using the postMessage() method (similar to XDM):

```
worker.postMessage("start!");
```