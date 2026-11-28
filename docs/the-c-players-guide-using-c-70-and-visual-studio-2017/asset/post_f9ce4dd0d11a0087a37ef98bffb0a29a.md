
```
Position nextMove;
if (board.NextTurn == State.X)
    nextMove = player1.GetPosition(board);
else
    nextMove = player2.GetPosition(board);
if (!board.SetState(nextMove, board.NextTurn))
    Console.WriteLine("That is not a legal move.");
}
renderer.Render(board);
renderer.RenderResults(winChecker.Check(board));
Console.ReadKey();
}
```

The first block of lines sets up the pieces of our game: a board, a win checker, a renderer, and two players.

The second piece is the “game loop” that makes our game tick. It draws the board, asks for a move from the current player, and updates the board. When the game has become a draw or a win for somebody, the loop ends, the results are displayed, and the program terminates.

This could have been a separate class, and would probably make sense to do so if we wanted to be able to play multiple rounds or configure rounds differently (like giving the player the option of playing a two-player game with two humans, or a one player game against the computer).

## Wrapping Up

This covers my implementation of this Tic-Tac-Toe problem. The full solution can be found on the book’s website if you want to download and run it: http://starboundsoftware.com/books/c-sharp/try-it-out/tic-tac-toe.

Again, my solution is one possible solution. It is not meant to be definitive, only to help you get unstuck if you run into problems, or illustrate a second alternative approach.

![](img/ddddba3d039d43c8e99a6f6b423dd855_163_0.png)

## Structs

### In a Nutshell

- A *struct* or *structure* is similar to a class in terms of the way it is organized, but a struct is a value type, not a reference type.
- Structs should be used to store compound data (composed of more than one part) that does not involve a lot of complicated methods and behaviors.
- All of the simple types are structs.
- The primitive types are all aliases for certain pre-defined structs and classes.

A few chapters ago we introduced classes. These are complex reference types that you can define and build from the ground up. C# has a feature called *structs* or *structures* which look very similar to classes organizationally, but they are value types instead of reference types.

In this chapter, we'll take a look at how to create a struct, as well as discuss how to decide if you need a struct or a class. We'll also discuss something that may throw you for a loop: all of the built-in types like **bool**, **int**, and **double** are actually all aliases for structures (or a class in the case of the **string** type).

### Creating a Struct

Creating a struct is very similar to creating a class. The following code defines a simple struct, and an identical class that does the same thing:

```
struct TimeStruct
{
    private int seconds;
    public int Seconds
    {
        get { return seconds; }
        set { seconds = value; }
    }
    public int CalculateMinutes()
    {
        return seconds / 60;
    }
}
```

```
class TimeClass
{
    private int seconds;
    public int Seconds
    {
        get { return seconds; }
        set { seconds = value; }
    }
    public int CalculateMinutes()
    {
        return seconds / 60;
    }
}
```

You can see that the two are very similar—in fact the same code is used in both, with the single solitary difference being the **struct** keyword instead of the **class** keyword.

### Structs vs. Classes

Since the two are so similar in appearance, you're probably wondering how the two are different.

The answer to this question is simple: structs are value types, while classes are reference types. If you didn't fully grasp that concept back when we discussed it in Chapter 16, it is probably worth going back and taking a second look.

While this is a single difference in theory, this one change makes a world of difference. For example, a struct uses value semantics instead of reference semantics. When you assign the value of a struct from one variable to another, the entire struct is copied. The same thing applies for passing one to a method as a parameter, and returning one from a method.

Let's say we're using the struct version of the **TimeStruct** we just saw, and did this:

```
public static void Main(string[] args)
{
    TimeStruct time = new TimeStruct();
    time.Seconds = 10;
    UpdateTime(time);
}

public static void UpdateTime(TimeStruct time)
{
    time.Seconds++;
}
```

In the **UpdateTime** method, we've received a copy of the **TimeStruct**. We can modify it if we want, but this hasn't changed the original version, back in the **Main** method. We've modified a copy, and the original still has a value of 10 for **seconds**.

Had we used **TimeClass** instead, handing it off to a method copies the reference, but that copied reference still points the same actual object. The change in the **UpdateTime** method would have affected the time variable back in the **Main** method.

Like I said back when we were looking at reference types, this can be a good thing or a bad thing, depending on what you're trying to do, but the important thing is that you are aware of it.

Interestingly, while we get a copy of a value type as we move it around, it doesn’t necessarily mean we’ve completely duplicated everything it is keeping track of. Let’s say you had a struct that contained within it a reference type, like an array, as shown below:

```
struct Wrapper
{
    public int[] numbers;
}
```

And then we used it like this:

```
public static void Main(string[] args)
{
    Wrapper wrapper = new Wrapper();
    wrapper.numbers = new int[3] { 10, 20, 30 };
    UpdateArray(wrapper);
}

public void UpdateArray(Wrapper wrapper)
{
    wrapper.numbers[1] = 200;
}
```

We get a copy of the **Wrapper** type, but for our **numbers** instance variable, that’s a copy of the reference. The two are still pointing to the same actual array on the heap.

Tricky little things like this is why if you don’t actually understand value and reference types, you’re going to get bit by them. If you’re still fuzzy on the differences, it’s worth a second reading of Chapter 16.

There are other differences that arise because of the value/reference type difference:

- Structs can’t be assigned a value of **null**, since **null** indicates a reference to nothing.
- Because structs are value types, they’ll be placed on the stack when they can. This could mean faster performance because they’re easier to get to, but if you’re passing them around or reassigning them a lot, the time it takes to copy them could slow things down.

Another big difference between structs and classes is that in a struct, you can’t define your own parameterless constructor. For both classes and structs, if you don’t define any constructors at all, one still exists: a default parameterless constructor. This constructor has no parameters, and is the simplest way to create new objects of a given type, assuming there’s no special setup logic required.

With classes, you can create your own parameterless constructor, which then allows you to replace the default one with your own custom logic. This cannot be done with structs. The default parameterless constructor creates new objects where everything is zeroed out. All numbers within the struct start at 0, all **bools** start at false, all references start at **null**, etc. While you can create other constructors in your struct, you cannot create a parameterless one to replace this default one.

### Deciding Between a Struct and a Class

Despite the similarities in appearance, structs and classes are made for entirely different purposes. When you create a new type, which one do you choose? Here are some things to think about as you decide.

For starters, you do have a particular need to have reference or value semantics? Since this is the primary difference between the two, if you’ve got a good reason to want one over the other, your decision is basically already made.

If your type is not much more than a compound collection of a small handful of primitives, a struct might be the way to go. For instance, if you want something to keep track of a person’s blood pressure, which
