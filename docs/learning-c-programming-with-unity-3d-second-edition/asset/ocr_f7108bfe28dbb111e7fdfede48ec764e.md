```
void UsingUsingOptionals()
{
    UsingOptionals();
    // "using an int 1 using a float 1"
    UsingOptionals(7);
    // "using an int 7 using a float 1"
    UsingOptionals(9, 13f);
    // "using an int 9 using a float 13"

    /* the following are not valid uses */
    /* of optionals */
    UsingOptionals(23f);
    UsingOptionals(, 31f);
}
```

The first use has no arguments, the second has an int for the first int, the third has an int and a float. The last two uses of the function are not valid. There is no version of the UsingOptionals() function that has one float argument. The empty int space followed by a float is also invalid since all parameter fields require some form of input before the list is usable.

To prevent further complication, use of the prefixes ref and out as we’ve used before in a parameter are also disallowed when assigning a default value to a parameter. The behavior of requiring a value in each parameter from left to right also means default values can only be assigned after required values are assigned.

```
void UsingOptionals(int i = 1, int j)
{
    Debug.Log("using an int " + i + " Optional parameters must appear after all required parameters
}
```

# 7.7.3 Named Parameters

Naming the arguments can be an easy way to make the parameters easier to read. In the case of CreateACube (string name, vector3 position), it’s pretty clear what the two parameters are for. And thanks to helpful pop-ups in MonoDevelop, we can get useful reminders telling us what each parameter is for.

![](bbox=[0.105, 0.715, 0.895, 0.755])

A less commonly used feature which gives us additional flexibility is the named parameter. If we consider a function that might have several different parameters, some of which might be optional, it’s easy to forget the order in which they are expected. Furthermore, if you want to use only one of the optional parameters but don’t necessarily want to override any of the others, then we’d have a problem trying to express this.