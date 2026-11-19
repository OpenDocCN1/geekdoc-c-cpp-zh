```
* This allows you to get a value for a particular hour. If there isn't
* a value, it will return None.
*
* @param hour the hour of the day to get. Should be between 0 and 23 inclusive.
* @return an Option of the value stored for that hour.
*/
def get(hour:Int) : Option[A] = values(hour)
```

```
/**
* Allows you to set the value in a particular hour.
*
* @param hour the hour of the day. Should be between 0 and 23 inclusive.
* @param v the new value to set.
*/
def update(hour:Int, v:A) = values(hour) = Some(v)
```

```
/**
* Allows you to set the value in a particular hour using a String for time.
*
* @param hour the hour of the day. Should be between 0 and 23 inclusive.
* @param v the new value to set.
*/
def update(time:String, v:A) = {
    val hour = hourFromTime(time)
    values(hour) = Some(v)
}
```

```
/**
* This method clears the value at a particular time.
*
* @param hour the hour to clear.
*/
def clear(hour:Int) { values(hour) = None }
```

```
/**
* This method clears the value at a particular time.
*
* @param hour the hour to clear.
*/
def clear(time:String) {
    val hour = hourFromTime(time)
    values(hour) = None
}
```

```
/**
* Allows you to combine two sets of data using a specified function.
*
* @param o the other set of data.
* @param f The function to apply to the two data types.
*/
def combine[o:ToValues[A] : f:(Option[A],Option[A])>Option[A] : ToValues[A] = {
    val ret = new ToValues[A]
    for((v,i) <- (values.o.values).zipped.map((v1,v2) => f(v1,v2)).zipWithIndex {
        ret.values(i)=v
    }
}
```