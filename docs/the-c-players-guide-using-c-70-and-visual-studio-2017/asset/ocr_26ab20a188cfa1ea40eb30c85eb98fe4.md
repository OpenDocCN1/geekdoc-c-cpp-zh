# # Using 'bool' in Decision Making

Remember when we first discussed data types in Chapter 6 that I told you about the **bool** type, and that it would turn out to be useful? We're there now. You can use variables with the **bool** type in making decisions; in fact, it is very common to do so. For instance, check out this block of code, which determines if a player has enough points to pass the level:

```
```csharp
int score = 45; // Ideally, this would change as the player progresses through the game.

int pointsNeededToPass = 100;

bool levelComplete;

if(score >= pointsNeededToPass)
    levelComplete = true;
else
    levelComplete = false;

if(levelComplete)
{
    // We'll be able to do more here later, as we learn more C#
    Console.WriteLine("You've beaten the level!");
}
```
```

Note that relational operators return or “give back” a **bool** value—meaning you can use a relational operator like == or > to directly assign a value to a **bool**:

```
```csharp
int score = 45; // Ideally, this would change as the player progresses through the game.

int pointsNeededToPass = 100;

// The parentheses below are optional.
bool levelComplete = (score >= pointsNeededToPass);

if(levelComplete)
{
    // We'll be able to do more here later, as we learn more C#
    Console.WriteLine("You've beaten the level!");
}
```
```

> **Try It Out!
> Even and Odd.** In Chapter 7, we talked about the remainder operator (%). This can be used to determine if a number is even or odd. If you take a number and divide it by 2 and the remainder is 0, the number is even. If the remainder is 1, the number is odd. Write a program that asks the user for a number and displays whether the number is even or odd.

# ## The '!' Operator

For helping with conditions and conditional logic, C# also has the **'!'** operator, which returns the logical opposite of what is supplied to it. A **true** becomes a **false**, and a **false** becomes a **true**. For instance:

```
```csharp
bool levelComplete = (score >> pointsNeededToPass);

if(!levelComplete) // If the level is NOT complete...
    Console.WriteLine("You haven't won yet. Better keep trying...");
```
```