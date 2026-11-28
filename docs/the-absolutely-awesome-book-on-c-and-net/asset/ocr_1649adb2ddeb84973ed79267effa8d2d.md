In earlier versions of the language without all these features, the equivalent block of code would be much longer:

```
if (weapon is Sword)
{
    var sword = weapon as Sword;
    if (sword.Durability > 0)
    {
        enemy.Health -= sword.Damage;
        sword.Durability--;
    }
}
else if (weapon is Bow)
{
    var bow = weapon as Bow;
    if (bow.Arrows > 0)
    {
        enemy.Health -= bow.Damage;
        bow.Arrows--;
    }
}
```

Several other minor features were added in C# 7.0 as well. We will mention only two of them:

**Out variables** allow declaration of variables at the place where they are first used as out arguments of a method.

```
if (dictionary.TryGetValue(key, out var value))
{
    return value;
}
else
{
    return null;
}
```

Before this feature was added, we had to declare the value variable in advance: