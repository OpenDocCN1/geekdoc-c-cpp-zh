```
```
Math.floor(6 * Math.random());
<< 4
```
```

It's a useful exercise to try and write a function that will generate a random number between two values.

# ## The Date Object

Date objects contain information about dates and times. Each object represents a single moment in time.

# ## Constructor Function

A constructor function is used to create a new date object using the new operator:

```
```
const today = new Date();
```
```

The variable today now points to a Date object. To see what the date is, we use the toString() method that all objects have:

```
```
today.toString();
<< 'Tue Feb 14 2017 16:35:18 GMT+0000 (GMT)'
```
```

If an argument is not supplied, the date will default to the current date and time. It's possible to create Date objects for any date by supplying it as an argument to the constructor function. This can be written as a string in a variety of forms:

```
```
const christmas = new Date('2017 12 25');
christmas.toString();
<< 'Mon Dec 25 2017 00:00:00 GMT+0000 (GMT)'

const chanukah = new Date('12 December 2017');
// First day of Chanukah
```
```