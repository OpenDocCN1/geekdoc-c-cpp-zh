Let's start with the first if() section of code. There’s nothing unusual here; it simply passes id back to the same function recursively to be dealt with an element at a time if it’s an array:

```
if (id instanceof Array)
{
for (var j = 0 ; j < id.length ; ++j)
Fade(id[j], start, end, msecs, interruptible, CB)
return
}
```

After that, the local variable stepval is created, like this:

```
var stepval = Math.abs(start - end) / (msecs / INTERVAL)
```

Its value is calculated by finding the difference between the start and end opacity values; that is, it subtracts one from the other and then passes the result through the Math.abs() function. This gives a positive integer representing the difference, like this:

```
Math.abs(start - end)
```

Then the length of time the fade should take, which has been passed as a value in milliseconds in the variable msecs, is divided by INTERVAL, which is the number of milliseconds between each frame of the transition (30 by default). The code for that is simple division:

```
(msecs / INTERVAL)
```

The first value (the start and end difference) is then divided by the second (the timing) and then assigned to the variable stepval.

# A Specific Case

Let’s see what value this calculation comes out by assuming that start has a value of 0, end has a value of 100, and msecs has a value of 1000. This gives us the following formula:

```
Math.abs(0 - 100) / (1000 / 30)
```

The calculation comes to 100 / (1000 / 30), and the answer is the value 3. In terms of this code, this means that, if the following three things are true:

+   1. The interrupt is going to take place once every 30 milliseconds,
+   2. You want the animation to take 1000 milliseconds,
+   3. There are 100 levels of opacity.

Then the distance between each level of opacity should be 3. In other words, to smoothly fade from a value of 0 to 100 over the course of 1 second, there will be 33.33 steps, separated by 3 levels of opacity.