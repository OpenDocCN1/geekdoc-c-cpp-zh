```
Debug.Log(someThings.GetType());
// Generics+ThreeThings'1[Generics+GenericZombie]
```

Well, it's a bit less clear, but we do know that it involves a Generics class, ThreeThings, and a 1, which indicates how many different types are involved along with a Zombie. Quite informative. Therefore, if var allows us to deal with any different type, why don't we use it more often? To be honest, the best reason is not because of code efficiency. The main reason why we don't want to use var so often is because of clarity. For instance, we can use the following code and give horrible nightmares to any programmer trying to follow our code.

```
int TellMeLies(float f)
{
    return (int)f;
}
```

```
void UseTellMeLies()
{
    var imAFloat = TellMeLies(11.8f);
    Debug.Log(imAFloat);
    // 11
}
```

This sends 11 to the Console panel; 11.8f is certainly not 11, and as such the var imAFloat is indeed telling lies. Were we to tell the truth from the beginning and use int imAFloat, we might have a clue right away that something is amiss with the naming of the integer imAFloat. This should prompt a meeting with the programmer concerned about naming variables clearly.
This can get a bit murky with generic classes, which don't have a specific constructor, but luckily the compiler will catch things for us.

```
class Stuff<T>
{
    T thing;
    public void AssignThing(T something)
    {
        thing = something;
    }
}
```

Here we can start with a generic class called Stuff<T>, that holds T thing. Then we make an available function afterward to assign T thing after the class has been instanced.

```
var what = new Stuff<int>();
what.AssignThing(1.0f);
// cannot convert from 'float' to 'int'
```

If we try the following assignment to assign a float value 1.0F to the Stuff<int>, we get an appropriate error telling us that we can't assign a float to an int.

![](bbox=[0.165, 0.912, 0.835, 0.942])