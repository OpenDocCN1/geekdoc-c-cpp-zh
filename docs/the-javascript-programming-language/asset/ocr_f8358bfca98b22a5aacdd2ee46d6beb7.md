# Chapter Summary

Objects consist of properties, which contain values. Property values can be, and often are, other objects.

Object values are actually references, so the exact same object can be referred to by multiple variables at the same time.

Every object contains a hidden reference to another object, called its prototype. When a request for a property is made on an object and the object doesn't have that property, the request is sent to the prototype.

A constructor creates a new object and assigns its prototype.

A JavaScript environment consists of native objects and host objects. The built-in objects are a subset of the native objects.

# Exercises

+   1.  Let p = { x: 1, y: [ 4, {z: 2} ] }. What is p.y[1]?

+   2.  What is the value of { x: 1, y: 2 }.y? Would you ever write something like that?

+   3.  What is the difference between p["dog"] and p[dog]?

+   4.  Write a function that takes in a song object, like the example in Section 4.1, and returns its duration in *minutes*. The duration stored in the object is in seconds.

+   5.  Write a function that takes in an array of song objects and returns the cumulative duration of all of the songs, in seconds.

+   6.  How many objects are created by the following *for* statement?

```
for (var i = 0; i < 100; i++) {
    alert({ x: 1, y: 2 });
}
```

+   7.  Given the point constructor in Section 4.3, write code that creates a point object, then assigns an integer value to its *toString* property. What happens when you call *alert* with this object? (You will need to try this code out; the answer is not in the text.)

+   8.  Write a constructor function suitable for constructing song objects like the song in the example in Section 4.1.

+   9.  Explain why adding *toString* to *Point.prototype* does not affect the way objects other than points are converted to strings.