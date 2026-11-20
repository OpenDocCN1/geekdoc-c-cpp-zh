```
ArrayList list = new ArrayList();
list.Add(1);
list.Add(1.0f);
list.Add(1.0);
list.Add("1");
/* Lists can have pretty much anything
 * added to them. The foreach loop
 * doesn't know what is in the list.
 */
foreach (int i in list)
{
    Debug.Log(i);
}
```

In the list, we have an int of 1, a string this, a float 1.0f, and a double 1.0 and a string "1". The foreach loop assumes int and this works fine with the first iteration. Setting a breakpoint here shows in the Locals panel an int i with a value of 1. So far so good. When we step through the code by pressing F11 to get to the next item in the list, we get an error.

> InvalidCastException: Cannot cast from source type to destination type. Warnings: Start () (at Assets/Warnings.cs:93)

InvalidCastException shows up in the Unity Console panel. Since float this isn't int, we get an error telling us what error was raised and in what line the error occurred on. This sort of debugging is only a contrived example setup to fail in a known location.

In most instances, problems like this aren't so easy to spot. The warnings and errors are often described with a line number, but it's not always easy to know why the exception was raised. Stepping into the code and checking out values is the only tool we really have to search for problems. To make things easier on yourself, it's sometimes better to break things out even more.

![](bbox=[0.2, 0.59, 0.8, 0.67])

To get a better look at each variable in play, highlight the i in the foreach loop. This "pins" the variable to the window. If we step into each step of the code the Visual Studio will open the following pop-up.

![](bbox=[0.13, 0.73, 0.87, 0.93])