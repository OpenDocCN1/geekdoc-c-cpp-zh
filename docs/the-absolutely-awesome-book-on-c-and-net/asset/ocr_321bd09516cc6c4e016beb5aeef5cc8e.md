listed as the first one in the switch statement:

```
```csharp
switch (weapon) {
    default:
        throw new ArgumentException($"Unsupported weapon type {weapon.GetType()}", nameof(weapon));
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
```

In the above sample, I introduced a bug which might not be completely obvious.

The case statements checking the type of the value will only match if the value is not null. There's no such precondition for the default code block. It will execute whenever none of the other blocks match, even if the value of the variable tested is null.

To prevent a NullReferenceException exception from being thrown, another newly introduced type of case statement can be used:

```
```csharp
switch (weapon) {
    default:
        throw new ArgumentException($"Unsupported weapon type {weapon.GetType()}", nameof(weapon));
    case Sword sword when sword.Durability > 0:
        enemy.Health -= sword.Damage;
        sword.Durability--;
        break;
    case Bow bow when bow.Arrows > 0:
        enemy.Health -= bow.Damage;
        bow.Arrows--;
        break;
    case null:
        break;
}
```
```