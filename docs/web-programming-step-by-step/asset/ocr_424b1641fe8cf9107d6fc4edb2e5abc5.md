# 11.2.3 Time Limits

So far the game affords the player infinite time to answer each problem. Our next challenge is limiting the user to a 5-second time limit. We'll need to use one of JavaScript's timer functions such as `setTimeout` or `setInterval`. But where/when do we start the timer? When does it stop? How long should we make its delay in milliseconds?

The player has 5 seconds to answer each problem, so 5000ms might seem like the right delay amount for our timer. But this provides an unpleasant user experience, because suddenly without warning the page will mark the user incorrect. The player will want to know how much time is left at any given moment. Instead of a 5-second timer delay, let's make a timer that ticks once per second, decreasing the visible time display by 1 second each time, until we hit 0.

Timer code can be hard to test and debug, and most students approach it in the wrong order. You may be tempted to rush in and start writing code to call `setTimeout` or `setInterval`. But let's take a different approach: Let's focus on the code that should run each the timer ticks, once per second, and manually test that code in Firebug before proceeding. Once we're pretty sure that code is done properly, we'll turn to the actual timer code.

On each tick, we should get the text from the span with id of time, which contains the number of seconds remaining (initially 5), and decrease this number by 1. If it reaches 0 without the user making a guess, we'll mark it as an incorrect answer and go to the next problem.

The task of grabbing the time text and decreasing it by 1 is a lot like the increment helper code we just wrote, except that it goes down by 1 instead of up by 1. Let's modify our increment method so that it accepts an optional second parameter: the amount to adjust the element's value by, with a default of 1. Let's also make `increment` return the new numeric value so that the caller can examine it if so desired. Example 11.40 shows this code, which uses the `||` operator to allow for the default increment of 1 if no amount (undefined) is passed.

```
// Adjusts the integer value of the text for the element with the
// given id by the given amount (by 1 if no amount is passed).
function increment(id, amount) {
  var number = parseInt($(id).innerHTML) + (amount || 1);
  $(id).innerHTML = number;
  return number;
}
```

# Example 11.40 Improved increment function

Now that we have a more flexible increment function, we can implement the timer-tick function with just a few lines of code. Every time a second passes, we should decrease the amount of time left by 1 using our `increment` function. If it hits 0, we should increment the total number of problems (to indicate that the user ran out of time and therefore got this problem incorrect), then advance to the next problem. Example 11.41 shows this code.

```
// Called by timer once per second
function tick() {
  var seconds = increment("time", -1);
  if (seconds < 0) { // time up!
    increment("total");
    nextProblem();
  }
}
```

# Example 11.41 Timer tick code