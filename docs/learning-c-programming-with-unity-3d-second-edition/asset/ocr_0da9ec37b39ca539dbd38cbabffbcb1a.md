To remedy the error that this produces, we'll have to use gameObject.AddComponent(). Therefore, the code should look a bit more like the following:

```
void UseZombie()
{
    //Zombie zombie = new Zombie();
    Zombie zombie = gameObject.AddComponent<Zombie>();
}
```

Now with the Zombie MonoBehaviour added to the gameObject, we can also fill in the Zombie's ThisFunction().

```
public void ThisFunction()
{
    Debug.Log("mmmuhh name is " + ZombieName);
}
```

Now we've created a gameObject that uses the IThis interface. Both Toaster and Zombie implement the same interface. Therefore, we can assign both a name and get that name to print. If you check the Unity attribute editor while running the code, you'll notice that a new component has been added to the Interfaces game object.

![](bbox=[0.313, 0.516, 0.686, 0.783])