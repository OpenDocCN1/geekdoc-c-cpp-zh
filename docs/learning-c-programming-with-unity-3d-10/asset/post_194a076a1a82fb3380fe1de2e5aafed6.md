

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_317_0.png)

### 6.4.3 What We've Learned

A class constructor is very useful and should almost always be created when you create a new class. We are also allowed to create multiple systems to use a constructor. We'll get around to covering that in Section 6.13.1 on function overrides, but we'll have to leave off here for now.

When building a class, it's important to think in terms of what might change between each object. This turns into options that can be built into the constructor. Giving each object the ability to be created with different options allows for more variations in game play and appearance. Setting initial colors, behaviors, and starting variables is easier with a constructor. The alternative would be to create the new object and then change its values after the object is already in the scene.

## 6.5 Arrays Revisited

By now, we're familiar with the bits of knowledge that we'll need to start writing code. In Chapter 7, we'll become more familiar with the integrated development environment known as MonoDevelop, and we'll go deeper into variables and functions.

Let's start off with a task. Programmers usually need something specific to do, so to stretch our knowledge and to force ourselves to learn more, we're going to do something simple that requires some new tricks to accomplish. If we're going to make a game with a bunch of characters, we're going to make and keep track of many different bits of information such as location, size, and type.

### 6.5.1 Using Arrays in Unity 3D

So far we've dealt with variables that hold a single value. For instance, int i = 0;, in which the variable i holds only a single value. This works out fine when dealing with one thing at a time. However, if we want a whole number of objects to work together, we're going to have them grouped together in memory.

If we need to, we could have a single variable for each box GameObject that would look like the following:

```
public class Example : MonoBehaviour
{
    public GameObject box1;
    public GameObject box2;
    public GameObject box3;
    public GameObject box4;
    public GameObject box5;
    public GameObject box6;
    public GameObject box7;
    public GameObject box8;
    public GameObject box9;
    public GameObject box10;
}
```

While this does work, this will give a programmer a headache in about 3 seconds, not to mention if you want to do something to one box, you'd have to repeat your code for every other box. This is horrible, and programming is supposed to make things easier, not harder on you. This is where arrays come to the rescue.

```
public class Example : MonoBehaviour
{
    public GameObject[] boxes;
}
```

Ah yes, much better, 10 lines turn into one. There's one very important difference here. There's a pair of square brackets after the GameObject to indicate that we're making an array of game objects. Square brackets are used to tell a variable that we're making the singular form of a variable into a plural form of the variable. This works the same for any other type of data.

```
//A single int
int MyInt;
//An array of ints
int[] MyInts;
//A single object
object MyObject;
//An array of objects
object[] MyObjects;
```

To tell the boxes variable how many it's going to be holding, we need to initialize the array with its size before we start stuffing it full of data. This will look a bit like the Vector3 we initialized in Section 3.10.2. We have a couple of options. We can right out tell the boxes how many it's going to be holding.

```
public class Example : MonoBehaviour
{
    public GameObject[] boxes = new GameObject[10];
}
```

Or we can initialize the number of boxes using the Start() function and a public int variable.

```
public class Example : MonoBehaviour
{
    public int numBoxes = 10;
    public GameObject[] boxes;
    //Use this for initialization
    void Start ()
    {
        boxes = new GameObject[numBoxes];
    }
}
```

In the above code, we're going to add a numBoxes variable and then move the initialization of the boxes variable to the Start () function using the numBoxes to satisfy the array size. In the Unity inspector panel you'll see a field "Num Boxes" appear rather than numBoxes. Unity automatically changes variable names to be more human readable, but it's the same variable.

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_319_0.png)

In the editor, we can pick any number of boxes we need without needing to change any code. Game designers like this sort of stuff. Once you run the game, the boxes array is initialized. To see what is contained in the array, you can expand the boxes variable in the Inspector panel and get the following:

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_319_1.png)

We've got an array filled with a great deal of nothing, sure. However, it's the right number of nothing. Since we haven't put anything into the array of GameObjects we shouldn't be surprised. So far everything is going as planned. Testing as we write is important. With nearly every statement we write, we should confirm that it's doing what we think it should be doing. Next we should put a new cube primitive into each one of the parts of this array.

### 6.5.1.1 Starting with 0

Zeroth. Some older programming languages start with 1. This is a carryover from FORTRAN that was created in 1957. Other programming languages mimic this behavior. Lua, for example, is a more modern programming language that starts with 1. C# is not like these older languages. Here we start with 0 and then count to 1; we do not start at 1. Thus, an array of 10 items is numbered 0 through 9.

Now we have an empty array, and we know how many things need to be in it. This is perfect for using a for loop. Numbering in C# may seem a bit strange, but a part of numbering in programming is the fact that 0 is usually the first number when counting.

We get accustomed to counting starting at 1, but in many programming paradigms, counting starts with the first number, 0. You might just consider the fact that 0 was there before you even started counting. Therefore, the first item in the boxes array is the 0th or zeroth item, not the first. It's important to notice that when dealing with arrays, you use square brackets.

```
void Start ()
{
    boxes = new GameObject [numBoxes];
    for (int i = 0; i < numBoxes; i++)
    {
    }
}
```

Right after we initialize the boxes array, we should write the for loop. Then we'll create a new box game object and assign it to the boxes.

```
void Start ()
{
    boxes = new GameObject [numBoxes];
    for (int i = 0; i < numBoxes; i++)
    {
        GameObject box =
            GameObject.CreatePrimitive(PrimitiveType.Cube);
        boxes [i] = box;
    }
}
```

Notice the notation being used for boxes. The boxes[i] indicates the slot in the array we're assigning the box we just made to. When the i = 0, we're putting a box into boxes[0]; when i = 1, we're assigning the box to boxes[1] and so on.

Items in the array are accessed by using a number in the square brackets. To check that we're doing everything right, let's run the code and check if the array is populated with a bunch of cube primitives just as we asked. Therefore, if you want to get some information on the fourth cube, you should use boxes[3]; again the 0th, pronounced "zeroth," item makes it easy to forget the index in the array we're referring to.

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_320_0.png)

So far this is promising. We created an array called boxes with 10 items. Then we wrote a for loop that creates a box on every iteration and then adds that box into a numbered slot in the boxes array. This is working well. Arrays lend themselves very well for iterating through.

We need to match the variable type with the type that's inside of the array. Because the array boxes[] is filled with type GameObject, we need to use GameObject on the left of the in keyword. To the right of the in keyword is the array we're going to iterate through.

