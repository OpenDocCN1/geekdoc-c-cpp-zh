+   2. Write a function that returns the average of all items in an array. For example, average([4, 5, 7, 2]) should return 4.5.

+   3. Write a function that returns the number of occurrences of a given character in a string. For example, given the string "Rat-a-tat-tat" and the character t, your function should return 5.

+   4. Explain, in detail, what is alerted by this script:

```
```javascript
var x = 5;
var f = function() { alert(x); var x = 10; alert(x); };
f();
alert(x);
```
```

+   5. Explain, in detail, what happens when you run this script:

```
```javascript
alert("Hello");
var alert = 2;
alert("World");
```
```

+   6. Write a function called twice that takes in a function f and a value x, and returns f(f(x)).

+   7. Define a function called toTheEighthPower that takes in a value x and returns x^8. Use the square function defined in this chapter and the twice function you defined in Exercise 6.

+   8. Suppose you tried to implement the squareAll function we wrote in Section 3.4 using the incorrect expression doAll(a, square()). Explain why this is wrong.

+   9. Suppose you were asked by an employer, teacher, or friend to write a function that determines whether a given function would ever finish or whether it would run forever. In other words, you are asked to fill in the body of this function:

```
```javascript
// Returns true if the call f() finishes; false if it runs forever.
var finishes = function(f) {
    // Fill this in...
}
```
```

Before attempting to implement this function, consider the following function:

```
```javascript
var paradox = function() {
    if (finishes(paradox)) {
        while (true) { }
    }
};
```
```