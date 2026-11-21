> > Note There are some occasions when a struct will be created on the heap rather than the stack. This most commonly happens when a class declares a field that is a struct type. When on object of such a class is created, the memory for the struct is allocated as part of the object on the heap rather than separately on the stack.

There are other differences between classes and structures concerning inheritance. These differences are covered in Chapter 12, “Working with inheritance.”

# # Declaring structure variables

After you’ve defined a structure type, you can use it in the same way you do any other type. For example, if you have defined the Time structure, you can create variables, fields, and parameters of type Time, as shown in this example:

```
```
struct Time
{
    private int hours, minutes, seconds;
    ...
}

class Example
{
    private Time currentTime;

    public void Method(Time parameter)
    {
        Time localVariable;
        ...
    }
}
```
```

> > Note As with enumerations, you can create a nullable version of a structure variable by using the ? modifier. You can then assign the null value to the variable, like so:

```
```
Time? currentTime = null;
```
```

# # Understanding structure initialization

Earlier in this chapter, you saw how you could initialize the fields in a structure by using a constructor. If you call a constructor, the various rules described earlier guarantee that all the fields in the structure will be initialized:

```
```
var now = new Time();
```
```