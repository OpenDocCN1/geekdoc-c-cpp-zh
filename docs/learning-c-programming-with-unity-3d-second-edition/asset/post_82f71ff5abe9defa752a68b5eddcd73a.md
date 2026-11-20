
The unusual use of an inner function can also be used to create an IEnumerator function to use as a co-routine. This can allow this one function to remain self-contained. In previous examples the functions used in a coroutine were all separate functions.

The parameter of the delayedCall is an Action which is a type of Delegate. To start the coroutine, we assign a lambda function in the delayedCall parameter in the StartCoroutine() function. An Action is a type of Delegate. Remember that we normally have to define a delegate's signature before we can use it. An Action is basically a collection of predefined delegate functions.

```
void UseMoreActions()
{
    int delay = 0;
    IEnumerator delayedCall(Action<int, int> action, int a, int b, float delayTime)
    {
        yield return new WaitForSeconds(delayTime);
        action(a, b);
    }
    Action<int, int> mult = (a, b) =>
    {
        Debug.Log("a * b = " + (a * b));
    };
    Action<int, int> add = (a, b) =>
    {
        Debug.Log("a + b = " + (a + b));
    };
    Action<int, int> sub = (a, b) =>
    {
        Debug.Log("a - b = " + (a - b));
    };

    StartCoroutine(delayedCall((a, b) => Debug.Log("a: " + a + " b: " + b), 2, 3, delay++));
    // a: 2 b: 3
    StartCoroutine(delayedCall(mult, 3, 5, delay++));
    // a * b = 15
    StartCoroutine(delayedCall(add, 7, 13, delay++));
    // a + b = 20
    StartCoroutine(delayedCall(sub, 23, 7, delay++));
    // a - b = 16
}
```

Some of the fun here is the reusing of code inside of a function. Three specific Actions are used in the above example: a mult, add, and sub. These print out a result after a delay provided by a co-routine. Without writing any additional code the above could continue to print many more lines of math once a second.

The Action has many pre-defined variations for input parameters. Func is another type of delegate that has a return value. The Func is an Action with a return value. When defining a Func you may notice that the auto-complete provided by Visual Studio has some additional notation.

![](img/c2d973d966e3bd0374c67db0671bafd0_594_0.png)

```
Func<int, int> intOutFunc = (x) => x * x;
int result = intOutFunc(3);
Debug.Log(result);
// 9
```

Assigning the Func above code returns the value to `int result` after processing 3. The Func uses generic types for both input and output. Generics allow for a great deal of flexibility.

## 7.20.2 Lambda Expressions

Lambda expressions are best recognized by the `=>` operator. This is sometimes called either the _becomes_ or the _points to_ operator. This wording is used because the left side becomes the expression to the right side of the `=>` operator. This works the same as the assignment operator `=`, only we're assigning a variable the result of an expression. The following code sample simply takes out some of the extra syntax used by the anonymous expression.

## 7.20.3 A Queue of Lambdas

Lambdas expand your ability to create different uses for events from within your code. Without writing many dozens of class functions you're able to assign unique behaviors to an object without needing to write hard-coded functions.

In a previous exercise we wrote a function that would start a co-routine based on a Movement enum. We'd then push different vectors into a queue to move an object around in the scene. Rather than a queue of co-routines, we can also create a queue of Lambda expressions.

```
class DoesThings : MonoBehaviour
{
    // stored list of Delegates
    public Queue<Delegate> ThingsToDo;

    /* a single function to start    */
    /* and execute the generate    */
    /* task list.                    */
    public void StartDoingThings()
    {
        IEnumerator DoSomeThings()
        {
            int thing = 0;
            while (ThingsToDo.Count > 0)
            {
                yield return new WaitForSeconds(1);
                ThingsToDo.Dequeue().DynamicInvoke(thing++);
            }
            Debug.Log("Done doing things.");
        }
        StartCoroutine(DoSomeThings());
    }
}
```

In the function where we start doing the things we include an inner function. The inner function is a simple IEnumerator that's called immediately after it's defined. The ThingsToDo Queue is a collection of delegates where we use `DynamicInvoke()` to call the code contained in the Queue.

```
GameObject capsule = GameObject.CreatePrimitive(PrimitiveType.Capsule);
DoesThings doorOfThings = capsule.AddComponent<DoesThings>();

// assign procedural task list
doorOfThings.ThingsToDo = new Queue<Delegate>();
for (int i = 0; i < 7; i++)
{
    // Delegate functions generated
    Action<int> action = (x) =>
    {
        Debug.Log("doing #" + x);
    };
    // assign them to the MonoBehaviour
    doorOfThings.ThingsToDo.Enqueue(action);
}
// start the task list
doorOfThings.StartDoingThings();
```

The `Action<int>` is added to the `ThingsToDo` Queue. The Lambda here is static, but it's possible to pick different Lambda functions to assign to the queue in the `MonoBehaviour` attached to the capsule. Running the code above will execute doing #1 to #6 as the functions in the queue are invoked.

## 7.20.4 What We've Learned

Lambda expressions are more useful than simply printing to the Console; they're often used to sort through arrays of data. The same goes for anonymous expressions, but it's more important that we use a lambda expression to do this.

## 7.21 Leveling Up

We've reached the end of a very difficult chapter. One of the most important topics that have been covered more than once is inheritance. We looked at several different systems about controlling the inheritance of a class. Special classes such as the abstract class and the interface control how inheritance is managed.

We've been working to become a functional programmer, or at least being able to talk to one. At this point, it should be plausible that you would be able to build some interesting behaviors and write something compelling.

When talking about special programming tricks and learning new idioms and patterns, a great deal of work can be done by reading code. Finding interesting projects on GitHub or any other open-source code sharing site is a good place to start.

Studying code is more than trying to just understand what each statement is trying to do. The hard part is to interpret what an entire function is doing, determine how it works, and check if it's doing something you haven't seen before.

If the code contains a new trick, learn how it works. If the structure looks interesting, try to understand why it was built in that way. If there is new syntax, look it up and figure out how it works. The more code you read, the more you'll learn.

In Chapter 8, we'll look at some more interesting tricks and some common patterns, and syntax that is often used by more skilled programmers. Of course, not everything will be covered in as much depth as it deserves, but it's a starting point.

## 8.1 What We'll Be Covering in This Chapter

If we've got this far together, we're in a good position to learn some of the more interesting aspects of the C# language. Not everything in this chapter is common in everyday programming, but it's all good to know, or at least know about.

We'll cover a few new tricks that include some style, some interesting syntax with LINQ, and more obscure number of tricks. A few design patterns and structure ideas will also be introduced. It's easy to get carried away with the new tricks and use them everywhere. It's important to remember when these tricks are useful and to use them in moderation.

- Readability
- Source control, revisited
- Debugging techniques
- Recursion
- Reflection
- LINQ
- Bitwise operations
- Attributes
- Architectures
- Design patterns

This chapter is relatively short in comparison to the Chapters 2 through 7. At this point, it should only act as a launch pad to start you on your own into further study. Many of the basic concepts that will be covered have a wider scope into themselves than can be covered in this book.

Concepts like architecture and their related systems often cover entire volumes of text that dive deep into topics about optimizations and use cases. In this chapter, we'll cover the topics only in a very superficial way.

There are some important tricks here: Bitwise operations are useful for enums and dealing with what are called flags. We'll also be covering some of the trickier topics of attributes and reflection. We'll also cover the last looping system called recursion in which a function calls itself.

## 8.2 Review

Previously we looked over the topics of events and some interfaces. There are hundreds of other common interfaces, but thanks to implementing a few of them and making our own interfaces, we should be able to understand what interfaces are and how they're used.

Delegate functions and anonymous functions are useful abbreviations of a named function. When you need to deal with delays and call backs, delegates and concurrent functions work together to wait for data without holding up your other functions.
