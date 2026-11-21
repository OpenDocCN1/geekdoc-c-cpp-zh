![](bbox=[0.112, 0.092, 0.763, 0.226])

However, what happens when we pass an invalid ms value such as 0?

![](bbox=[0.112, 0.292, 0.882, 0.61])

We get the error we expected, but the setTimeout also runs and we see waited 0ms. The callback function executes twice, because the function didn't terminate when the error occurred. We can solve this by putting the setTimeout in an else statement or adding a return in the error condition:

```
// wait for ms milliseconds
function wait(ms, callback) {
    ms = parseFloat(ms);

    // invalid ms value?
    if (!ms || ms < 1 || ms > 3000) {
        const err = new RangeError('Invalid ms value');
        callback( err, ms );
    }
```