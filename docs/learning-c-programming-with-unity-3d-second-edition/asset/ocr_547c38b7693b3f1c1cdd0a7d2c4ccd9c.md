```
int myInt = 1;

void Start ()
{
    Debug.Log(myInt);
}

void Update ()
{
    Debug.Log(myInt);
}
```

Placement of a variable at the class scope has little effect on where it's used. The code above can be rearranged easily. The code below will behave the same as the code above.

```
void Start ()
{
    Debug.Log(myInt);
}

void Update ()
{
    Debug.Log(myInt);
}

int myInt = 1;
```

The functions and variables act in the same way, irrespective of where they appear in the class. However, class scope is easy to override with other variables of the same name. This is called variable collision, the effects of which you should be aware of, as discussed in Section 7.4.

```
int myInt = 2;
Debug.Log(myInt);
```

![](bbox=[0.28, 0.755, 0.52, 0.785])

If we declare a variable of the same name in more than one place then it will be overridden by the newest version of our variable. If you were to run this script in your scene, you'd have the Console printout 2 because of the line that preceded the print function call.

There are problems with how variables can collide with one another. And the best way to avoid this problem would be to come up with good names for your variables. What happens if we try to use both versions of myInt?