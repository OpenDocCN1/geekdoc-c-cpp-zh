# 4.11.3.1 Not!

If we are looking for a false value to trigger an evaluation of code, we’d need to look for a not true to evaluate the if statement. This code will look slightly different, as it includes the ! operator.

```
void Start ()
{
    if (!SomeBool)
    {
        transform.Rotate(new Vector3(45f, 0f, 0f));
    }
}
```

This change reverses the behavior of the if statement. If you leave SomeBool as false when the if statement is evaluated, then code inside of the curly braces is evaluated. In this case the i is called a “not.” The not looks for a false value to determine if the if statement will be evaluated, or rather it reads the SomeBool as what it is not.

We can use this in another way with another equality operator.

```
void Start ()
{
    int a = 1;
    int b = 1;
    SomeBool = (a != b);
}
```

The != operator is read as “not equal,” which looks at the following and returns false. When a = 1 and b = 1, they are equal. SomeBool is asking, Is a not equal to b? The answer is false: a is not not equal to b. The logic can get a bit awkward, but it’s the same as a double negative in English grammar.

# 4.11.4 Flowcharts

Flowcharts, sometimes called activity diagrams, are often used to graph out an algorithm, or flow of logic. This makes a whiteboard in a programmer’s office a sort of visual work space for testing out a concept to create a piece of code. There is software available that can reverse engineer code and build a flowchart diagram to help visualize where the code is doing.

In the 1970s, Paul Morrison of IBM wrote a book on flow-based programming. This book takes the idea of flowing data between nodes connected by lines to write software. Unfortunately, the concept has yet to take hold, and traditional written code remains prominent. The concept is still powerful, and learning how flowcharting works is helpful.

The flowchart involves three parts: a beginning and end, logic, and a sequence. Code we’ve written so far is like the below:

```
void Update ()
{
    int i = 1;
    if (i < 10)
    {
        Debug.Log("i is less than 10");
    }
}
```

This code can be translated into nodes with the following diagram:

![](bbox=[0.336, 0.823, 0.664, 0.936])