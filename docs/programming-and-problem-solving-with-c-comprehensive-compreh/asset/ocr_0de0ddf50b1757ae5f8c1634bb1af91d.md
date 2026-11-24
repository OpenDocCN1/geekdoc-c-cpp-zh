![](bbox=[0.24, 0.08, 0.76, 0.46])

# Figure 15.7 The Slicing Problem Resulting from Passing by Value

The slicing problem also occurs with assignment operations. In the statement

```
baseClassObject = derivedClassObject;
```

only the data members that the two objects have in common are copied. Additional data members contained in derivedClassObject are not copied.

With passing by reference, the slicing problem does not occur because the address of the caller's argument is sent to the function. To see how this approach works, let's change the heading of our Print function so that someEntry is a reference parameter:

```
void Print(TimeOfDay& time)
```