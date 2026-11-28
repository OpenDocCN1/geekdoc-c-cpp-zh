```
if(nullableBool.HasValue)
bool actualValue = nullableBool.Value;
```

You can also use the null-coalescing operator (??) to assign a default value if a nullable type is null:

```
bool actualValue = nullableBool ?? false;
```

The actualValue variable will contain the value of nullableBool if it has a value, or if it's null, it will be false.

(The null-coalescing operator can also be used in every other situation where null might show up. It's not just useful with nullable types.)

Nullable types can't be created from reference types, but that's OK because they already support null.

It is interesting to note that while Nullable<T> nominally makes value types be able to have a value of null, Nullable<T> is still a value type, and can't even contain a null reference itself. Instead, it basically associates an additional bool value with the rest of the data. If this is extra value is true, then the normal value is assumed to be good. If it's false, then Nullable<T> will throw exceptions when trying to access the data. The ability to treat it as though it can actually take on a value of null is magic that the compiler takes care of for you.

# Simple Null Checks: Null Propagation Operators

C# 6.0 introduced another new feature called null propagation, succinct null checking, or the null propagator operator that is quite powerful. One of the greatest annoyances of programming in many programming languages, especially object-oriented languages like C# is null checking.

Let's say we have a HighScoreManager class that has a Scores property that contains an array of items in order from highest to lowest. Each score is represented with an instance of the HighScore class, which has a reference to the player that got the score, which has the player's name. (I know, that's kind of a mouthful.) To get the player's name that has the highest score, your code might look like this:

```
private string GetTopPlayerName()
{
    return highScoreManager.Scores[0].Player.Name;
}
```

That's all fine and good until you realize that there are five things in this statement that might be null. If any of those pieces is null, you're looking at a null reference exception which could bring your program to a crashing halt and veiled threats from angry users about their friends in the KGB, mafia, and/or something about them sending you on a "vacation" to the Spice Mines of Kessel. (Some people take their NullReferenceExceptions very seriously.)

The point is, checking for null in your code is a good idea. If there is any chance that something could be null, checking to make sure it's not is good defensive coding practice.

So what does that do to our code?

```
private string GetTopPlayerName()
{
    if(highScoreManager == null) { return; }
    if(highScoreManager.Scores == null) { return; }
```