```
characterClass classA = characterClass.fighter;
characterClass classB = characterClass.wizard;
characterClass classC = characterClass.thief;
characterClass multiclass = classA | classB | classC;
```

The | operator is able to compound as many values as there are bits to work with. With the above code, the multiclass is now fighter, a wizard, or a thief. To check which of these classes multiclass is, we use the same statement as we did earlier. To check if multiclass contains the bits required to be a thief, we use the same statement:

```
characterClass t = multiclass & characterClass.thief;
```

and t is indeed a thief.

```
bool isThief = t == characterClass.thief;
```

Therefore, isThief in this case is true. However, now we're starting to repeat ourselves, and as any programmer should do, we should make our lives easier by writing a function to do all of this stuff for us. So where do we start? Logically, we'll want to begin with the same processes. We started with adding bits to a value, so we should start there.

# 8.9.7 Setting Bitwise Flags

After assigning a characterClass, it's time to add one. The enum isn't something we can extend, so we'll want to use something like addClass(my current class, class im adding) that would look like the following:

```
public characterClass addClass(characterClass a, characterClass b)
{
    return a | b;
}
```

So we have something like the following:

```
characterClass newbie = characterClass.farmer;
newbie = addClass(newbie, characterClass.wizard);
```

Now newbie is a wizard. To extend to a second class, we'd use the following.

```
newbie = addClass(newbie, characterClass.archer);
```

By using newbie in the addClass() function, we're adding a second value to the newbie enum. To remove a class, we'll want to do something similar.

```
public characterClass removeClass(characterClass a, characterClass b)
{
    return a ^ b;
}
```

This means that if we use removeClass(newbie, characterClass.archer), we'll take the archer flag back out.

Of course, we could use a bool to check if a class contains a value with the following function:

```
public bool containsClass(characterClass a, characterClass b)
{
    return (a & b) == b;
}
```