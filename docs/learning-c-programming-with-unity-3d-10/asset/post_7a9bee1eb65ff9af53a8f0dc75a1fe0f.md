
If we start with Time.fixedTime, we should see how that behaves by itself. We get a printout to the console starting with 0, which then counts up at one unit per second. Therefore, if we want some sort of action 3 seconds later, we can set a timer to 3 seconds from 0.

```csharp
void Update ()
{
    if (Time.fixedTime > 3)
    {
        print("Time Up");
    }
}
```

If Time.fixedTime is greater than 3, "Time Up" is repeatedly printed to the console. However, we want that to print only once, since we want only one thing to happen when our if statement is executed. To do this, we should add in some way to increment the number we're comparing Time.fixedTime to.

```csharp
float NextTime = 0;
void Update ()
{
    if (Time.fixedTime > NextTime)
    {
        NextTime = Time.fixedTime + 3;
        print("Time Up");
    }
}
```

With a class scoped variable called NextTime, we can store our next "Time up" time and update it when it is reached. Running this code prints "Time up" once the game starts. If NextTime was declared to 3, then we'd have to wait 3 seconds before the first Time Up is printed to the console. Therefore, now, we have a timer. We should next add some sort of counter, so we know how many times the if statement was executed.

```csharp
float NextTime = 0;
int Counter = 10;
void Update ()
{
    if (Counter > 0)
    {
        if (Time.fixedTime > NextTime)
        {
            NextTime = Time.fixedTime + 3;
            print("Time Up");
            Counter--;
        }
    }
}
```

First, add in int Counter = 10 to store how many times we want to run our if statement. If the Counter is greater than 0, then we need to check our Time.fixedTime if statement. Once the timer is reset, we need to decrement our Counter by 1. Once the counter is no longer greater than 0, we stop. There's a cleaner way to do this.

```csharp
float NextTime = 0;
int Counter = 10;
void Update ()
{
    if (Counter > 0 && Time.fixedTime > NextTime)
    {
        NextTime = Time.fixedTime + 3;
        print("Time Up");
        Counter--;
    }
}
```

We can reduce the extra if statement checking the counter value. To merge if statements, use the && conditional operator. If either side of the && is false, then the if statement is not evaluated. Because there's no code in the if statement checking the counter, there's no reason why it can't be combined with the if statement it's containing.

Now, we have a timer and a counter. We can make this more useful by exposing some of the variables to the editor.

```csharp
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

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_278_0.png)

Now we can replace print("Time Up") with a more useful function. Once we've got the chops, we'll start replacing boxes with zombies, the code below serves as a good example for now.

```csharp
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

This little block of code will slowly pop a new cube into existence around the scene origin. We're using Counter to multiply against 2 so each box object will appear in a different place along the x coordinate.

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_279_0.png)

You can speed up the process by lowering the timer value we just added. What if we wanted to have more than one box created at each counter interval? This objective can be accomplished using either a while or a for statement being run inside of the if statement.

```csharp
public float NextTime = 0f;
public float Timer = 0.5f;
public int Counter = 10;
void Update ()
{
    if (Counter > 0 && Time.fixedTime > NextTime)
    {
        NextTime = Time.fixedTime + Timer;
        int randomNumber = Random.Range(1, 10);
        for (int i = 0; i < randomNumber; i++)
        {
            GameObject box =
            GameObject.CreatePrimitive(PrimitiveType.Cube);
            box.transform.position =
            new Vector3(Counter * 2f, i, 0);
        }
        Counter--;
    }
}
```

Adding in the for loop is the easiest way to do this. Random.Range(); is a new function that returns a number between the first argument and the second argument. We're just testing this out so we can use any number to start with.

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_280_0.png)

Okay, looks like everything is working as we might have expected. We should take out the numbers we're using in the Random.Range() and make them into more public parameters for use in the editor:

```csharp
public float NextTime = 0f;
public float Timer = 0.5f;
public int Counter = 10;
public int MinHeight = 1;
public int MaxHeight = 10;
public float HorizontalSpacing = 2f;
public float VerticalSpacing = 1f;
void Update ()
{
    if (Counter > 0 && Time.fixedTime > NextTime)
    {
        NextTime = Time.fixedTime + Timer;
        int randomNumber = Random.Range(MinHeight, MaxHeight);
        for (int i = 0; i < randomNumber; i++)
        {
            GameObject box =
            GameObject.CreatePrimitive(PrimitiveType.Cube);
            box.transform.position = new Vector3(Counter *
            HorizontalSpacing, i * VerticalSpacing, 0);
        }
        Counter--;
    }
}
```

Adding more variables to control spacing will also make this more interesting.

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_281_0.png)

By tweaking some of the parameters, you can build something that looks like this with code alone! The reason why we should be exposing so many of these variables to the editor is to allow for creative freedom. The more parametric we make any system, the more exploration we can do with what the numbers mean.

If you feel adventurous, then you can add in a second dimension to the stack of cubes.

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_281_1.png)

Look at that. What started off as some cube-generating system turned into some 3D pixel art city generator.

```csharp
public float NextTime = 0f;
public float Timer = 0.5f;
public int Counter = 10;
public int MinHeight = 1;
public int MaxHeight = 10;
public float HorizontalSpacing = 2f;
public float VerticalSpacing = 1f;
void Update()
{
    if (Counter > 0 && Time.fixedTime > NextTime)
    {
        NextTime = Time.fixedTime + Timer;
        for (int j = 10; j > 0; j--)
        {
            int randomNumber = Random.Range(MinHeight, MaxHeight);
            for (int i = 0; i < randomNumber; i++)
            {
                GameObject box =
                GameObject.CreatePrimitive(PrimitiveType.Cube);
                box.transform.position =
                new Vector3(Counter * HorizontalSpacing,
                i * VerticalSpacing,
                j * HorizontalSpacing);
            }
            Counter--;
        }
    }
}
```

If we spend more time on this, then we can even start to add on little cubes on the big cubes by setting scale and position around each of the cubes as they are generated. We won't go into that right now, so I'll leave that to you to play with.

## 5.14.2 Adding in Classes

The GameObject box is limited by what a box generated by GameObject can do. To learn a more complex behavior, we should change this from GameObject to a more customized object of our own creation.

After the Update () function, add in a new class called CustomBox.

```csharp
class CustomBox {
public GameObject box = GameObject.CreatePrimitive(PrimitiveType.Cube);
}
```

In this CustomBox class, we'll add in the same code that created the box for the previous version of this code; however, we'll make this one public. The accessibility needs to be added so that the object inside of it can be modified. Next, replace the code that created the original box in the Update () function with the following:

```csharp
CustomBox cBox = new CustomBox();
cBox.box.transform.position = new Vector3(Counter * HorizontalSpacing, i * VerticalSpacing, j * HorizontalSpacing);
```

Note the cBox.box.transform.position has cBox, which is the current class object and then .box, which is the GameObject inside of it. The box GameObject is now a member of the CustomBox class. To continue, we'll add in a function to the CustomBox class to pick a random color.

```csharp
void Update ()
{
    if (Counter > 0 && Time.fixedTime > NextTime)
    {
        NextTime = Time.fixedTime + Timer;
        for (int j = 10; j > 0; j--)
        {
            int randomNumber = Random.Range(MinHeight, MaxHeight);
            for (int i = 0; i < randomNumber; i++)
```
