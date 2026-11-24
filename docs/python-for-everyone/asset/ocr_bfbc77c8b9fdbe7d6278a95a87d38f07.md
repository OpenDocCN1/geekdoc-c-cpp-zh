![](bbox=[0.246, 0.09, 0.888, 0.31])

These clocks have common behavior, but each of them has a different state. Similarly, objects of a class can have their instance variables set to different values.

The click method advances the _value instance variable by 1.

```
def click(self) :
    self._value = self._value + 1
```

A method definition is very similar to a function with these exceptions:

+   * A method is defined as part of a class definition.
+   * The first parameter variable of a method is called self.

A method can access the instance variables of the object on which it acts.

We will cover the syntax of the method header and the use of the special self parameter variable in the following sections. For now, it is sufficient to note that instance variables must be referenced within a method using the self parameter (self._value).

Note how the click method increments the instance variable _value. Which instance variable? The one belonging to the object on which the method is invoked. For example, consider the call

```
concertCounter.click()
```

This call advances the _value variable of the concertCounter object. No argument was provided to the click method even though the definition includes the self parameter variable. The self parameter variable refers to the object on which the method was invoked—concertCounter in this example.

Let us look at the other methods of the counter class. The getValue method returns the current _value:

```
def getValue(self) :
    return self._value
```

This method is provided so that users of the Counter class can find out how many times a particular counter has been clicked. A class user should not directly access any instance variables. Restricting access to instance variables is an essential part of encapsulation. This allows a programmer to hide the implementation of a class from a class user.

The reset method resets the counter:

```
def reset(self) :
    self._value = 0
```