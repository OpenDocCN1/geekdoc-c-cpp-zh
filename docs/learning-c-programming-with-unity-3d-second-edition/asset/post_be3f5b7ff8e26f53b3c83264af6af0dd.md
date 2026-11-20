
## Basics: The Building Blocks of Code

After covering the small parts that make up code, it’s time to start learning how all the parts come together to create a behavior. Creating data is easy: keeping the data organized is harder. Adding logic to do something with the data is harder still. That said, it’s not impossible; otherwise, no one would write code.

This chapter covers how a statement of code works and where the power that drives the code originates. Programming is much less enigmatic when you understand the mechanisms that drive it. To understand why code behaves the way it does, it’s important to know your way around the language.

### 4.1 What Will Be Covered in This Chapter

This chapter is about getting past the simple details and going into the structure of code. This process is somewhat comparable to learning the grammar of the C# programming language. We’ll cover the basics about the different types of logic statements and looping statements.

Logic allows you to pick different actions based on the result of a calculation. If you want to tell a human to run away from a zombie or run to a human for help, you’ll need logic to control the human’s behavior. Logic takes data, makes a comparison, and chooses which section of code to execute.

Looping statements can read and react to more than one data set. If you’re in a room with any number of zombies, you’ll need to take them into account all at once. Looping statements are an integral part of any programming language. We’ll see why they’re so useful in this chapter, in which we discuss the following topics:

- Building a game starting with input
- Creating a new class
- Directives: The keyword `using`
- Functions
- Order of operation
- Scope
- Keyword `This`
- Logic and operators
- Loops
- Warnings and errors

### 4.2 Review

Before getting ahead of yourself, it’s important to remember some of what we just covered. We will be learning many new tokens in this chapter. A token, as we know, is the smallest element that makes up a statement.

Statements are tokens organized to accomplish a task. Tokens can be keywords, or words reserved by C# for special purposes. Some tokens are used to separate statements, and others are used to assign values to variables.

A keyword cannot be used for anything other than what it has been reserved for. Some keywords can be used only in a specific context. Several keywords are used only if you’ve defined a specific library, where they have been defined; we’ll discuss some of these topics later in this chapter.

When you create a variable, you’ve created a token. Some variables exist only in the context they were created in; the control of this existence is called scope, something which is coming up in this section as well. As a reminder, when you invent a word to identify a variable that word becomes a new token.

Once created, the token can be used in many ways: you can apply an operation to a token and use it to assign values to other variables. These operations all happen in a very specific order. Create a variable, execute an operation or an expression, assign the value. This is what makes C# an imperative language.

### 4.3 Building a Game—Part 1

Building an entire game is a large undertaking, to say the least. Creating a core game play mechanic is something that should be prototyped in different forms. In short, when you’re learning, it’s better to make many simple small games or test cases to explore a single mechanic. Then the classes you write for input, navigation, inventory, score, etc. It’s best to write code that can be copied to a larger project.

Designing a complete game with backstory, character development can be done in parallel with the core functionality of what the player does from moment to moment. Often, what you’re able to accomplish as an engineer influences the kind of story you’re able to convey. A vast open world with many different stories would take hundreds of hours to build content. Narrowing the scope of your project is important.

At the beginning of almost every game development project, the input. It’s also quite interesting since Unity 3D has a lot of options on how to deal with getting Input. Keyboards, Game Controllers, the Mouse, Touch Screens, and any number of alternative systems count as “input” in a broad sense. But let’s just get something simple working first.

In the Unity-SampleGame project, open the Scenes/Section 4.3 Unity scene. In the hierarchy, find the game object called TransformPrimitive with a DirectMousePosition script attached. Open the DirectMousePosition.cs in Visual Studio to follow along. This is about as simple as it can get.

```
// Update is called once per frame
void Update() {
    gameObject.transform.position = Input.mousePosition;
}
```

This may not be the most useful of input systems, but it’s useful to see what Input.mousePosition is doing. After pressing the Play-In-Editor button you might be able to observe the TransformPrimitive in the Unity scene moving around rather quickly as the mouse moves around over the Game window. Select the game object and take a look at the Inspector panel’s transform values. The x and y values increase as the mouse gets further away from the lower left corner of the game window.

The lower left of the Game window puts lower numbers into the Transform of the GameObject, the top right pulls larger numbers in there. If the game camera is only looking at what is near the center of the world, then you’ll rarely see the TransformPrimitive in view unless your mouse is near the lower left of the game view; truly not a useful input system.

We learned something, you can move an object with the mouse, though erratically. Mouse X and Y turn into game object X and Y. The game view’s origin or x = y = 0 coordinate is at the lower left and the maximum values are at the top right.

![](img/c2d973d966e3bd0374c67db0671bafd0_137_0.png)

The above image shows some values assigned to the Transform of the TransformPrimitive in the Inspector. The cursor moved toward the middle of the view of the game while being played in the editor shows values in the hundreds taken from the mouse coordinates. As expected, the X and Y values change as the mouse moves around on the game view. The Z is left at 0 since the screen is a 2D image.

#### 4.3.1 Mouse Point

To make better use of the input values, we'll want to use the mousePosition data. Open the Section 4.3.1 Unity scene to observe a better way to use the mouse position. Selecting objects, pointing at a position, and drawing lines need mouse positions translated into world coordinates to work. Many common tasks have starting points built into Unity 3D.

Our Unity scene to follow has a MousePointController object with MousePoint.cs script attached. To start, the code gets the camera used to see the game. One quick way is to use the Main Camera, or in this case code `myCamera = Camera.main;` does this for us. To move the transform primitive to where the mouse cursor is pointing, we use `myTransformObject = GameObject.Find("TransformPrimitive");` to find the object in the scene.

```
myCamera = Camera.main;
myTransformObject = GameObject.Find("TransformPrimitive");
```

Now that we have a reference to the two objects being updated in each frame, we'll start to use them in the Update() function provided by Unity. In the Update() function we'll use what's called a ray, a mathematical type that is basically a starting point in 3D space with a direction. That ray will start with the Main Camera in the scene, and point at the mouse position in the screen to the world.

Once the ray is cast, Unity provides a physics system that takes the ray and checks if it collides with anything in the world. That method is called `Physics.Raycast();` and that updates what is called a `RaycastHit` with the outcome from the `Physics.Raycast();` Physics uses the mousePosition to create a line from the center of the game camera through the mousePosition on the screen and into the game world. If Physics tells us we've intersected with something, then we put the TransformPrimitive at the location where the hit occurs.

```
Ray ray = myCamera.ScreenPointToRay(Input.mousePosition, Camera.MonoOrStereoscopicEye.Mono);
RaycastHit hit;
if (Physics.Raycast(ray, out hit))
{
    myTransformObject.transform.position = hit.point;
}
```
