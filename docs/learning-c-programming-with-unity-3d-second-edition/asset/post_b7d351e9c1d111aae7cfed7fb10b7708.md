
This code will produce a simple white line that starts at the origin and points up in the y-axis unit. Rays are useful tools that show an object’s direction or angle of movement. We’ll take a closer look once we get more used to how Gizmos are used. Assuming the object with the script applied is a cube at the origin of the scene, you’ll have a similar effect to the following figure:

![](img/c2d973d966e3bd0374c67db0671bafd0_398_0.png)

## 6.15.4 Using Gizmos

```
Gizmos.DrawLine(transform.position, Vector3.zero);
```

The Gizmos DrawLine() from transform.position to Vector3.zero traces a line from the object’s center to the scene origin. The appearance of the Gizmos class cannot function outside of the OnDrawGizmos() function. Using the Gizmos class in an Update() function will not produce any results.

![](img/c2d973d966e3bd0374c67db0671bafd0_398_1.png)

Now we’re drawing a bunch of white lines from the center of the Gizmo game objects to the center of the world. To make use of this we can attach a Player class to an object in the scene and have the spheres draw a line to it.

Gizmos are intended to help debug a scene and provide various visual aids to the game designer to help setup a scene.

## 6.15.5 What We’ve Learned

Unity 3D has many tools built in for doing vector math functions. It’s a good idea to figure out how they’re used. We’ll explore as many different uses of these tools as we can, but we’re going to be hard pressed to see all of them.

A Gizmo is a handy tool to help see what your code is trying to do. Gizmos draw lines, boxes, and other shapes. You can even have text printed into your 3D scene for debugging purposes. Again, we’ll try to use as many of the different Gizmos as we can.

The sort of optimization we did here is in the reduction of lines of code only. There was no actual change to the speed at which the code here was executed. There are some cases in which a line or two should be added to speed things up.

For now, we’re going to focus on keeping our code clear and readable. Later, we’ll learn some basic programming idioms. Programming idioms are little tricks that programmers often use to reduce complex tasks to just a line or two. They’re sometimes rather cryptic, but once you understand them, they’re quite useful.

## 6.16 goto Labels

We’ve gone through several of the usually employed logical controls in Section 4.11.3. This time we have the goto keyword. It is a commonly misused control statement, and it’s about time we learned about how it’s used.

The goto keyword allows you to jump around in a statement. The non-linear behavior is one of the reasons why most programmers would tell you to avoid using goto if it’s unnecessary. When using many goto statements, you end up making your code difficult to read as you need to jump around to follow the flow. It’s still important to understand how goto works if you come across it so lets go ahead and learn how goto works.

A goto statement is the keyword goto followed by an identifier, which is referred to as a _label_. This looks like `goto MyLabel;` which tells C# which label to go to, in this case as `MyLabel;` which is the identifier followed by a colon.

To follow along, open the GotoLabels_Scene in the Chapter6 Unity Project, then open the GotoLabels script found on the GotoLabels game object in the scene. A goto statement should be encapsulated by some sort of logical statement. It’s very easy to get caught in a loop with a goto statement. This has a similar behavior to `for(;;)` and `while (true)` which will hold Unity 3D in an endless loop forcing you to kill the process from the Task Manager.

```
StartOver:
    goto StartOver;
```

Using a label and a goto in this way will create an infinite loop that will require you to kill Unity 3D from the Task Manager.

![](img/c2d973d966e3bd0374c67db0671bafd0_400_0.png)

- label is initially ignored.
- executes what might be after the label as normal.
- goto tells C# to go up to StartOver:
- executes what might be after the label as normal.
- Without an escape condition this repeats forever.

The statement `StartOver:` acts as bookmark. Initially the bookmark has no effect on how code is executed. Anything after the identified label is executed as normal. When the `goto` is reached execution jumps to the bookmark and continues executing code from that point on. There's nothing wrong with the above statement syntactically, and it's just not very useful. The flow of execution can be controlled by other means between the label and the `goto` statement.

```csharp
int num = 0;

StartOver:

num++;
if (num > 3)
{
    goto Stop;
}

Debug.Log("Looping: " + num + " times.");
goto StartOver;

Stop:

Debug.Log("Stopped.");
```

This code runs until num has incremented to more than 3. Then the `goto Stop;` is reached and we skip over the `Debug.Log();` and `goto StartOver;` statements and continue after the `Stop:` label. The console in Unity 3D has the following output. In this case the `goto Stop;` acts as our escape from the repeating loop.

![](img/c2d973d966e3bd0374c67db0671bafd0_401_0.png)

This is the same as `for(int i = 0; i < 3; i++)`; only some might find it a bit harder to read. Of course, it’s up to you to choose when to use a goto statement, but there are some useful cases. Finding a good reason to use the goto statement comes with experience in spotting when it might be useful. Because they’re tricky to use and to read, most programmers shy away from using them at all. We’re learning as much as we can in this book, so we may also learn how it’s used.

## 6.16.1 Skipping Down

In a very simple form a goto label can be used to skip code based on a condition.

```
int num = 0;/* setting this to 1 */
if (num > 0)/* will jump our code */
{
    /*
     * /
    goto FirstLabel; /* from here--> */
} /* /
Debug.Log("Before FirstLabel:"); /* skipped */
FirstLabel: /* */
Debug.Log("After FirstLabel:"); /*--> to here */
```

By adding in a public int num to the class, we’re able to pick the goto label we’re using. If we set num to 0, then both print statements will be executed. If the number is greater than 0, then only the second “After FirstLabel.” print function will be executed.

When we started off with the switch statement, we looked at the keyword case. The case keyword set up conditions which the statement would skip through till a case fits the statement. It then executed the code that followed the case.

switch and goto statements share the colon (:) notation for labels. However, goto lets you set up labels anywhere in a code block, whereas the switch statement allows labels only within the switch statement. When goto is used, it sends the software to the line following the label it was told to jump to.

## 6.16.2 Zombie State Machine

In the GoToLabels_Scene are some ZombieWithStates game objects. On these is a ZombieWithStates script. The script has an enum MovementStates where we’ve defined an Idleing, Wandering, Looking, Chasing, and Feeding.

For this project we’ll create a zombie which stands around for a moment. After some time, the zombie may decide to look for a meal or just wander before standing around again. If the zombie encounters a meal they’ll pursue for a moment, then eat or give up and go back to standing around.

```csharp
public enum MovementStates
{
    Idleing,
    Wandering,
    Looking,
    Chasing,
    Feeding,
}
```

```csharp
public MovementStates MovementState;
public float StateTimer;
```

Labels can allow us to group statements together in a single function. The intent would be to allow us to quickly prototype different behaviors. After a state change check we use a switch statement to jump our execution to different labels later in the same function. This acts as a hub to determine where in the function to go to.

```csharp
switch (MovementState)
{
    case MovementStates.Idleing: goto Idle;
    case MovementStates.Wandering: goto Wander;
    case MovementStates.Looking: goto Look;
    case MovementStates.Chasing: goto Chase;
    case MovementStates.Feeding: goto Feed;
}
```

The labels live at the bottom of the Update() function waiting to be filled in with their behaviors. For now, we've just added a Debug.Log() in place to update which state the Zombie is in.

```csharp
Idle:
Debug.Log("Idle");
goto UpdateTimer;

Look:
Debug.Log("Look");
...
goto UpdateTimer;

Wander:
Debug.Log("Wander");
...
goto Look;

Chase:
Debug.Log("Chase");
...
goto UpdateTimer;

Feed:
Debug.Log("Feed");
...
goto UpdateTimer;
```
