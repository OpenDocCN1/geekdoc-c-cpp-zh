

## 3.5.1 Expressions

The subjects of your statements are called identifiers. An assignment statement is used to give an identifier a value. When you read “The menu has kale for lunch and broccoli for dinner.” The C# version might look a bit like the following:

```
private enum Food
{
    kale,
    broccoli
}
Food lunch = Food.kale;
Food dinner = Food.broccoli;
```

Assignment statements often incorporate some sort of operation. These are called expressive statements. Different from expressing an emotion, expressions in code look more like “x + y.” Expressions process data. After processing, the result of an expression can be assigned to a variable. We’ll learn more about variables and assignments in Section 3.10.2. Literals can also be used in an expression, for example myInt = x + 1; where 1 is a literal, but x may be a variable assigned before this expression. Together, x + 1; is an expressive statement, but x and 1 alone are not.

A collection of statements is called a code block, like a building block, something that’s used to build. When writing a story, we call a collection of sentences a paragraph. The statements in a block of code work with each other to accomplish a task. An expression can also ask a block of code to execute. This is called an invocation expression or an expression that invokes a method.

## 3.5.2 How Unity 3D Executes Your Code

When a class is created, the contained instructions are not carried out at the same time. As it’s been explained, each collection of parts in a class is made up of lines of text called statements. Each statement is carried out in order. Where the computer starts is usually depending on which collection of statements it’s told to start with. You’re in charge of how the code is started.

Unity 3D provides us with a function called Start(), which we’ll go into later. However, this is the preferred place to begin our code using Unity 3D. Once Start() is called, the computer goes to the first line in Start() and begins to carry out the instructions written there. As the computer gets to each statement the computer starts on the left of the statement and works its way to the right. Basically, a computer reads code like you’re reading this sentence. In our examples we’ll add code to the Start() method provided by Unity to run code when a scene is first started. If we want to repeat our code with every frame then we’ll use the Update() method.

This is different from other development environments which often use Main() as their first place to begin running the code. When you start writing software in other environments you’ll most likely start with Main(). We don’t have to get into that right now, but it’s good to know once you’re done with this book.

## 3.5.3 Thinking in Algorithms

An algorithm is a step-by-step process. This lends itself to being written in an imperative programming language like C#, which executes operations one at a time and in order. Algorithms are written with statements starting at a beginning statement and finishing that statement before moving on to the next.

Just because we know what an algorithm doesn’t mean it’s any easier to create one. Therefore, how do we go about writing the all-important algorithms? The first thing should be how you might accomplish any given task by hand.

As an example, say we’re a computer surrounded by a mob of zombies. Thankfully, computers are very fast so we can do a lot before the zombies can get to us. With this in mind, we’re going to want to focus on the zombie closest to us. Unfortunately, computers are also very dumb, so there's nothing which allows us to just guess at which one is the closest.

First, we're going to need to know how far away every zombie is from our point of view. Therefore, the computer would probably start with measuring the distance from itself to every zombie available to make a measurement to. After that we're going to have to compare zombies and distances, so we'll start with the first zombie we found and compare its distance to the next zombie we found.

If the next zombie is closer, we'll have to remember that one as being the closest one we've come across. Otherwise, if the next one is farther away, then we can forget about him and move on to the next zombie and compare numbers again. Once we've gone through all the zombies, we should have identified the zombie who is the closest one to us.

The process which we just thought through is an algorithm for finding the zombie closest to us. It's not complex, but we had to do a few steps to get it. First, we needed to get a list of all the zombies we needed to sort through. After that it was an iterative process, by which we needed to remember one zombie as the closest one, then compare others against him to decide whether he would retain the status of being the zombie nearest to us. We'll be going over many of these problem-solving thought processes as we learn how to program.

This algorithm would look something like the following code block:

```
void Update()
{
    // Gather Data
    float closestDistance = Mathf.Infinity;
    GameObject closestGameObject = null;
    GameObject[] allGameObjects = FindObjectsOfType<GameObject>();

    // Process Data
    foreach(GameObject g in allGameObjects)
    {
        // Gather Data
        bool notMe = g is this.gameObject;

        // Process Data
        if (notMe)
        {
            // Gather Data
            Vector3 otherPosition = g.transform.position;
            Vector3 mPosition = transform.position;
            Vector3 difference = otherPosition - mPosition;
            float distance = difference.magnitude;

            // Process Data
            if(distance < closestDistance)
            {
                closestDistance = distance;
                closestGameObject = g;
            }
        }
    }

    // Gather Data
    Vector3 myPosition = transform.position;
    Vector3 closestPosition = closestGameObject.transform.position;
    Color red = Color.red;

    // Process Data
    Debug.DrawLine(myPosition, closestPosition , red);
}
```

We won't cover the entirety of how this code works, as we are yet to discuss the bulk of what's going on here, but in short, we gather data, then process data. We repeat the pattern of gathering data, then processing it. At the beginning, we gather data; a starting distance, a close game object and all the game objects in the scene. Then we process it with `foreach(GameObject g in allGameObjects)`. This happens again once in the foreach loop. You can see the pattern in this example, but this pattern exists throughout most programming tasks. Gather the data you need, then process it.

Just for a proof of concept we draw a line from the object. Because the script is attached to the object, we draw a line from the object the script is attached to toward the object selected as the closest. The scene will look something like this:

![](img/c2d973d966e3bd0374c67db0671bafd0_90_0.png)

To view this open the StatementsAndExpression_Scene in the Editor and press the Play-in-Editor button, then switch over to the Scene panel. The Debug.DrawLine is not visible in the Game view and is only visible in the Scene editor. You can move some of the objects around the sphere to see the red line switch to different objects as they change distances. We put the code in the Update() method to make sure that the line is always visible, and the closest object can change if you move the objects around.

Programming is a lot more about thought process than it is about processing. In other words, programming is less about how to do multiplication as it is about what to do with the result of a multiplication. In our everyday life we take for granted the everyday things we do on a regular basis. However, take a moment and really consider the complexity involved with something as simple as breathing. Your diaphragm is receiving signals from your autonomic nervous system, causing several chemical reactions in the diaphragm's muscle tissue, which then pull proteins toward one another causing it to contract. This in turn creates a lowered air pressure in your lungs, which pulls in air. A number of chemical processes allow the oxygen in the atmosphere to enter your blood stream. Thankfully, all of this happens without our thinking of it because of chemistry and physics. In programming, nothing is so automatic.

### 3.5.3.1 Wash, Rinse, Repeat

In our everyday life we see instructions written everywhere. However, if we follow instructions too closely we'd run into problems. If you interpreted, for example, the instructions on most shampoo labels like a computer we'd run out of shampoo the first time we used it.

To interpret the “wash, rinse, repeat” instructions like a computer we’d wash our hair, rinse it, then wash our hair, then rinse it, then wash our hair, then rinse it, ... you get the picture. You’d continue the process until you run out of shampoo. Because there are no further instructions, once the shampoo has run out, a computer would send out an error of some kind. There wasn’t a number given for how many times the instructions should be followed; there was no way to terminate the process, as a programmer would say. A computer would need to have the “shampooing” process killed to stop washing its hair. Simply put, computers lack common sense.

Here’s a simple scenario: A spouse tells the programmer to go to the grocery store and says “Get some bacon, if there’s milk get three.” The programmer comes home with three packs of bacon, and no milk. If this makes sense, then you’re thinking like a programmer. There are conditions to tell the programmer to get three packs of bacon if milk was available; just the fact that there was milk meant bringing home 3 x bacon.

## 3.5.4 What We've Learned

Programmers are often a group of literal thinkers. A programmer uses a different thought process from the artist. In terms of order of operation, programmers take things one step at a time. An artist tends to start with a broad picture, then refines detail where necessary. This process in programming terms is an imperative procedure, a step-by-step process where operations are carried out in a linear fashion.

As an artist or newcomer to programming, this imperative process can be a bit out of the ordinary. With some time and practice, however, this paradigm of thinking will become second nature. The approaches a programmer and an artist would take to solve a problem often diverge.

To learn how to write code is to learn how to think like a programmer. This may sound a bit awkward, but perhaps after some work, you’ll understand why some programmers seem to think differently than everyone else.

## 3.6 Keywords

Keywords are special words, or symbols, that tell the compiler to do specific things. For instance, the keyword class at the beginning of a line tells the compiler you are creating a class. A class declaration is the line of code that tells the compiler you’re about to create a new class.

```
class ClassName
{
}
```

The order in which words appear is important. English requires sentences and grammar to properly convey our thoughts to the reader. In code, C# or otherwise, programming requires statements and syntax to properly convey instructions to the computer.

