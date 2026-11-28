# Q81. What is pattern matching and how is it supported in C# 7?

Pattern matching combines two operations:

+   checking whether a value matches a certain shape, and

+   retrieving information from matching values.

Before C# 7, the two operations always had to be performed separately.

For example, the following code first tests if a value is of a certain type and then casts it accordingly to make all the information inside it, accessible:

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
```