the time we reach C# 10, we will hardly be able to recognize the code as C#.

At the time of writing, the latest major language version is 7.0. With its release in 2017, it's still fairly recent, therefore its new features aren't yet used often.

# Most of us are still very much used to writing C# code without the advantages it brings.

The main theme of C# 7.0 was pattern matching which added support for checking types in switch statements:

```
switch (weapon)
{
    case Sword sword when sword.Durability > 0:
        enemy.Health -= sword.Damage;
        sword.Durability--;
        break;
    case Bow bow when bow.Arrows > 0:
        enemy.Health -= bow.Damage;
        bow.Arrows--;
        break;
}
```

There are multiple new language features used in the above compact piece of code:

+   - The case statements check for the type of the value in the weapon variable.
+   - In the same statement, a new variable of the matching type is declared which can be used in the corresponding block of code.
+   - The last part of the statement after the when keyword specifies an additional condition to further restrict when its block of code will be executed.

Additionally, the is operator was extended with pattern matching support, so that it can now be used to declare a new variable similarly to case statements:

```
if (weapon is Sword sword)
{
    // from here on, the sword variable is in scope
}
```