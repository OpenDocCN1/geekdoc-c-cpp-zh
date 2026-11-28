I also changed the whitespace to make all of the => elements line up. This spacing is a common practice to increase the readability of the code. It puts it into a table-like format.

# CASE GUARDS

Switches have a feature called a guard expression or a case guard. These allow you to supply a second expression that must be evaluated before deciding if a specific arm matches. We can use this to have our snake rule apply only to long snakes:

```
int ScoreFor(Monster monster)
{
    return monster switch
    {
        Snake s when s.Length >= 3 => 7,
        Dragon => 50,
        - => 5,
    };
}
```

A snake with a length of 4 will match both expressions on the first arm. A snake with a length of 2 only matches the pattern but not the guard, so the first arm will not be picked.

Once we have a guard expression, it can make sense to have multiple declaration patterns for the same type. The following gives 7 points for long snakes and 3 for others.

```
int ScoreFor(Monster monster)
{
    return monster switch
    {
        Snake s when s.Length >= 3 => 7,
        Snake => 3,
        Dragon => 50,
        - => 5,
    };
}
```

Order matters. If you reverse the top two lines, the length-based pattern would never get a chance to match. If the compiler detects this, it will create a compiler error to flag it.

You can use case guards with any pattern.

# THE PROPERTY PATTERN

The property pattern lets you define a pattern based on an object's properties. For example, ancient dragons should be worth far more than other life phases. We can show that with the pattern below:

```
int ScoreFor(Monster monster)
{
    return monster switch
    {
        Snake s when s.Length >= 3 => 7,
        Dragon { LifePhase: LifePhase.Ancient } => 100,
        Dragon => 50,
        - => 5,
    };
}
```