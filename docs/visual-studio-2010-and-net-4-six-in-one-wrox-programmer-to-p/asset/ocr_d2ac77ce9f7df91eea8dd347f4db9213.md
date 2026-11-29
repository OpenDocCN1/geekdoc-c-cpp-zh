# LISTING 24-9 (continued)

```
```csharp
var macaws = new List<Macaw>
{
    new Macaw ( NickName = "Georgey" , Age = 32 ),
    new Macaw ( NickName = "Bella" , Age = 4 ),
    new Macaw ( NickName = "Grey" , Age = 11 ),
};

var macawsToDogs = TransformMacawTo(macaws, TransformToDog);
var macawsToEagles = TransformMacawTo(macaws, TransformToEagle);
var dogsToEagles = TransformDogTo(dogs, TransformToEagle);
}

public static IEnumerable<Pet> TransformMacawTo(
    IEnumerable<Macaw> pets,
    Func<Macaw, Pet> transformation)
{
    foreach (var pet in pets)
        yield return transformation(pet);
}

public static IEnumerable<Pet> TransformDogTo(
    IEnumerable<Dog> pets,
    Func<Dog, Pet> transformation)
{
    foreach (var pet in pets)
        yield return transformation(pet);
}

static Dog TransformToDog(Macaw macaw)
{
    return new Dog ( NickName = macaw.NickName, Age = macaw.Age );
}

static Eagle TransformToEagle(Pet pet)
{
    return new Eagle ( NickName = pet.NickName, Age = pet.Age );
}
}
```
```

In the TransformMacawTo function, the Func<Macaw, Pet> delegate is used, while in the TransformDogTo function, a Func<Dog, Pet> argument is passed.

Two functions, TransformToDog and TransformToEagle, are responsible for performing the “magical change” of pets. The following lines of codes utilize variance:

```
```csharp
var macawsToDogs = TransformMacawTo(macaws, TransformToDog);
var macawsToEagles = TransformMacawTo(macaws, TransformToEagle);
var dogsToEagles = TransformDogTo(dogs, TransformToEagle);
```
```