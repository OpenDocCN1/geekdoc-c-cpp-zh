```
class VampireClass : BaseMonsterClass
{
    public int BloodSucked;
    public override int TakeDamage(int damage)
    {
        return HitPoints - (damage / 2);
    }
}
```

Perhaps we've decided vampires are more durable than zombies, we'll make the vampire take half the damage that is dealt to him. Using public override tells the function to take over the original use of the Monster.TakeDamage() function. This allows us to reuse the same function call on both zombies and vampires. For the Zombie, we'll return the default result of the Monster.TakeDamage() function by using return base.TakeDamage(damage);. Remember, the keyword base allows us to refer the original implementation of the code. The following appears in the Zombie:

```
public override int TakeDamage(int damage)
{
    return base.TakeDamage(damage);
}
```

In the Start() function, we'll make the following uses of zombie and vampire. The following code produces 5 and 8:

```
Debug.Log(zombie.TakeDamage(5));
Debug.Log(vampire.TakeDamage(5));
```

This looks useful, though remember that we're dealing with int values and not float. When we divide int by 5 by 2, we get 3, not 2.5. When building new objects, the goal is to reuse as much code as possible. Likewise, we can leave the TakeDamage() out of the zombie altogether if we don't need to make any changes.

However, it's sometimes unclear what's going on and might end up being less obvious when damage is dealt to the two monsters. In the end though, it's up to you to choose how to set up any functions that are inherited from your base monster class.

This should serve as a fair example as to what objects and classes are created in the way they are. When functions and variables are separated in classes, they allow you to compartmentalize for very specific purposes. When you design your classes, it's important to keep object-oriented concepts in mind.

# 6.13.3 Object

Changing behaviors of previously implemented functions is fundamental to object-oriented programming (OOP). The base class from which all classes in Unity 3D inherit is object. The .Net Framework provides object as a foundation for any other class being created. This allows every new object a common ground to communicate between one another.