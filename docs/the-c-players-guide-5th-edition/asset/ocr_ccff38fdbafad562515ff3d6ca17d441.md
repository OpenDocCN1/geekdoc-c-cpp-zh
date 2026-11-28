as though it had been a normal `.` or `[]` operator. So if `_scoreManager` is null, then the above code returns a null value without calling `GetScores()`. If `GetScores()` returns null, the above code returns a null without accessing index 0.

These operators do not cover every null-related scenario—you will sometimes need a good old-fashioned `if (x == null)`—but they can be a simple solution in many scenarios.

# The Null Coalescing Operator: ??

The *null coalescing operator* (`??`) is also a useful tool. It takes an expression that might be null and provide a value or expression to use as a fallback if it is:

```
```
private string GetTopPlayerName() // No longer needs to allow nulls.
{
    return _scoreManager?.GetScores()?[0]?.Name ?? "(not found)";
}
```
```

If the code before the `??` evaluates to null, then the fallback value of `"(not found)"` will be used instead.

There is also a compound assignment operator for this:

```
```
private string GetTopPlayerName()
{
    string? name = _scoreManager?.GetScores()?[0]?.Name;
    name ??= "(not found)"; // No compiler warning. `??=` ensures we have a real value.
    return name;
}
```
```

# The Null-Forgiving Operator: !

The compiler is pretty thorough in analyzing what can and can’t be null and giving you appropriate warnings. On infrequent occasions, you know something about the code that the compiler simply can’t infer from its analysis. For example:

```
```
string message = MightReturnNullIfNegative(+10);
```
```

Assuming the return type of `MightReturnNullIfNegative` is `string?`, the compiler will flag this as a situation where you are assigning a potentially null value to a variable that indicates null isn’t allowed. But assuming the method name isn’t a lie (which isn’t always a safe assumption), we know the returned value can’t be null.

To get rid of the compiler warning, we can use the *null-forgiving operator*: `!`. (C# uses this same symbol for the Boolean *not* operator, as we saw earlier in the book.) This operator tells the compiler, “I know this looks like a potential null problem, but it won’t be. Trust me.”

Using it looks like this:

```
```
string message = MightReturnNullIfNegative(+10)!;
```
```

You place it at the end of an expression that might be null to tell the compiler that it won’t actually evaluate to null. With the `!` in there, the compiler warning will go away.

There’s a danger to this operator. You want to be sure you’re right. I’ve had times where I thought the compiler was wrong, and I knew better, but after studying the code a bit more, I realized the compiler was catching things I had missed. Use `!` sparingly, but use it when needed.