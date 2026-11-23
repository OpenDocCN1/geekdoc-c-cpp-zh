![](bbox=[0.13, 0.1, 0.68, 0.28])

FIGURE 22-3
Repeating timer created with interval of 200

The first timer in this example is added to the queue at 205 milliseconds but can't be executed until after the 300-millisecond mark. While the timer code is being executed, another copy is added to the queue at 405 milliseconds. At the next interval, 605 milliseconds, the first timer code is still being executed, and there is already one instance of the timer code in the queue. As a result, timer code is not added to the queue at that point. The timer code added at 405 milliseconds is then executed right after the timer code that was added at 5 milliseconds.

To avoid the two downfalls of repeating timers with setInterval(), you can use chained setTimeout() calls in the following pattern:

```
setTimeout(function() {
    //processing

    setTimeout(arguments.callee, interval);
}, interval);
```

This pattern chains calls to setTimeout(), creating a new timer each time the function is executed. The second call to setTimeout() uses arguments.callee to get a reference to the currently executing function and set another timer for it. The advantage is that new timer code isn't inserted into the queue until the previous timer code has been executed, ensuring that there won't be any dropped intervals. Furthermore, you are guaranteed that the next time the timer code is executed, it will be at least the interval specified, avoiding back-to-back runs. This pattern is used most often for repeating timers, as in this example:

```
setTimeout(function() {
    var div = document.getElementById("myDiv"),
        left = parseInt(div.style.left) + 5;
    div.style.left = left + "px";

    if (left < 200) {
        setTimeout(arguments.callee, 50);
```