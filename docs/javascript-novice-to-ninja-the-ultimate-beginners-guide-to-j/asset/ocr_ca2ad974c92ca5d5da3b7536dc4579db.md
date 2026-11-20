```
diwali.getTime();
<< 1508367600000
```

This can be useful for incrementing dates by a set amount of time. For example, a day can be represented by 1000 * 60 * 60 * 24 milliseconds:

```
const christmasEve = new Date(christmas.getTime() - 1000 * 60 * 60 * 24) // one day before Christmas
christmasEve.toString();
<< "Fri Dec 26 2014 00:00:00 GMT+0000 (GMT)"
```

The getTimezoneOffset() method returns the difference, in minutes, between the local time on the computer and UTC. For example, my timezone is currently the same as UTC, so it returns 0:

```
new Date().getTimezoneOffset();
<< 0
```

# Setter Methods

Most of the getter methods covered in the previous section have equivalent setter methods. These are methods that can be used to change the value of the date held in a Date object. Each of the methods takes an argument representing the value to which you update the date. The methods return the timestamp of the updated date object.

As an example, we can change the value of the date stored in the diwali variable so that it contains the date of Diwali in 2018, which is on Wednesday, November 7, 2018:

```
diwali.setDate(7);
<< 1507330800000
```