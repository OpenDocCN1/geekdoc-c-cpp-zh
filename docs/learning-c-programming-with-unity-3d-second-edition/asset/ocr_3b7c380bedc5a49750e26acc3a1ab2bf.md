# 4.8 Scope: A First Look

Encapsulation is the term given to where data can be accessed from. The amount of accessibility is called scope. The visibility of a variable to your logic changes depending on where it appears.

Encapsulation can hide, or change the accessibility of data between statements, functions, and classes. Another way to think about it is keeping data on a need-to-know basis. This invisibility is intended for several reasons. One reason is to reduce the chances of reusing variable names.

```
// Use this for initialization
void Start ()
{
    for (int i = 0; i < 10; i++)
    {
        Debug.Log(i);
    }
}
```

# 4.8.1 Class Scope

To get a better look at how scope and encapsulation work together, Open the Scope_Scene in the Chapter 4 Unity Project. Attached to the Scope GameObject is the Scope script. When the scene is run, the code attached to the Scope GameObject will run as normal.

```
// Use this for initialization
void Start ()
{
    for (int i = 0; i < 10; i++)
    {
        Debug.Log(i);
    }
}
```

The MyInt variable exists at the class scope level. MyInt can be used in any function that lives in the class scope. The example code you're looking at will produce the following Console output:

![](bbox=[0.25, 0.735, 0.75, 0.84])

Both Start() and Update() live in the class scope so both can see the MyInt variable. Therefore, the following code will send a 1 to the console. Both Start() and the Update() functions will keep sending 1s to the Console window.