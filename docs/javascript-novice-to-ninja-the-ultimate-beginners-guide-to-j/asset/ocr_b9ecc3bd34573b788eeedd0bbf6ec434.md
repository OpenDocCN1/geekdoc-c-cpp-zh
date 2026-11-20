+   - Maps
+   - if and else statements
+   - switch statements
+   - while loops
+   - do ... while loops
+   - for loops
+   - Iterating over a collection
+   - Project — we'll use arrays, loops and logic to ask multiple questions in our quiz

# Arrays

An array is an ordered list of values. To create an array literal, simply write a pair of square brackets:

```
const myArray = [];
<< []
```

You can also use an array constructor function:

```
const myArray = new Array();
<< []
```

Both of these produce an empty array object, but it's preferable to stick to using array literals because of a variety of reasons¹ ... and they require less typing!

Arrays are not primitive values but a special built-in object, as we can see when we use the typeof operator:

1. http://stackoverflow.com/questions/885156/whats-wrong-with-var-x-new-array