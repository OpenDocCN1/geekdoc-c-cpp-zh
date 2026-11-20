```
{
    NextTime = Time.fixedTime + 3;
    print("Time Up");
    Counter--;
}
}
```

We can reduce the extra if statement checking the counter value. To merge if statements, use the && conditional operator. If either side of the && is false, then the if statement is not evaluated. Because there's no code in the if statement checking the counter, there's no reason why it can't be combined with the if statement it's containing.

Now, we have a timer and a counter. We can make this more useful by exposing some of the variables to the editor.

```
public float NextTime = 0;
public float Timer = 3;
public int Counter = 10;
void Update ()
{
    if (Counter > 0 && Time.fixedTime > NextTime)
    {
        NextTime = Time.fixedTime + Timer;
        print("Time Up");
        Counter--;
    }
}
```

Add in public before some of the existing variables, and for good measure, let's get rid of the 3 which we're adding to Time.fixedTime and make that into a variable as well. This is common practice; use some numbers to test a feature, and then once the feature roughly works, change some of the numbers into editable parameters that may be handed off to designers.

![](bbox=[0.28, 0.57, 0.72, 0.67])

Now we can replace print("Time Up") with a more useful function. Once we've got the chops, we'll start replacing boxes with zombies, the code below serves as a good example for now.

```
public float NextTime = 0f;
public float Timer = 0.5f;
public int Counter = 10;
void Update ()
{
    if (Counter > 0 && Time.fixedTime > NextTime)
    {
        NextTime = Time.fixedTime + Timer;
        GameObject box =
        GameObject.CreatePrimitive(PrimitiveType.Cube);
        box.transform.position = new Vector3(Counter * 2f, 0, 0);
        Counter--;
    }
}
```