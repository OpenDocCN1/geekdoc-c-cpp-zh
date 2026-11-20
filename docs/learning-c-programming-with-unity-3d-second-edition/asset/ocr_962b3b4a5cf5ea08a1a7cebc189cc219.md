By knowing how many zombies are around, you can change a zombie's behavior, making them more aggressive, perhaps. Maybe only after five zombies have been spawned, they'll join one another and perform a dance routine. Having a shared property makes keeping track of a similar variable much easier.

When the same code is run without static before the numZombies variable, the following output is the result:

![](bbox=[0.23, 0.203, 0.775, 0.403])

The numZombies value is independent to each instance of the zombie class. When each new Zombie instance is created it's numZombies int is initialized independently to 0. When the Start() function is called in each zombie instance the numZombies value is incremented independently from 0 to 1. Therefore when white, rob and stubbs call their own Start() function their own instance of the numZombies int is incremented, numZombies doesn't get incremented for all zombies because it's not static.

This is an interesting concept here. Up to this point, we've been thinking of classes as encapsulated independent entities. With the static keyword, there's a way to keep the separated objects connected to one another through a variable. This raises the question: Can this be done with functions?

# 5.5.3 Static Functions

Static functions act on behalf of all instances of the class they are a member of. They work only with static variables of the class. If we extend our zombie class with a new static function, we can use the zombie class to call a static function that can read static variables. To make the static function accessible to other classes we need to make the static function public as well.

```
```csharp
public static void CountZombies()
{
    Debug.Log(numZombies);
}
```
```

Then we'll add a call to Zombie.CountZombies(); to find out how many zombies have been created in the Update() function of the static class, by adding it to the if (aKey) code block.

```
```csharp
bool aKey = Input.GetKey(KeyCode.A);
if (aKey)
{
    Zombie.CountZombies();
}
```
```