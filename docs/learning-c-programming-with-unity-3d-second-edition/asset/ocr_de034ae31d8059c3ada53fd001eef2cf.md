```
public static void AnotherExtension(this FinalizedObject finalObj, int someArg)
{
    Debug.Log("AnotherExtension: " + someArg);
}

public static void AnotherExtension(this AnotherSealedClass anotherClass, int anotherArg)
{
    anotherClass.SealedFunction(anotherArg);
}
```

The second version of AnotherExtension just changes the type for the first argument. In technical terms it's the same function with a different signature, this is allowed since it's now a regular function override.

```
finalizedObject.AnotherExtension(7);
// AnotherExtension: 7

AnotherSealedClass another = new AnotherSealedClass();
another.AnotherExtension(3);
//SealedFunctions's sealedArg:3
```

In the same FinalizedObjectExtension static class the ExtendingAnotherSealedClass function uses a different signature. This allows for both the first example of the finalized object and the anotherSealedClass to have access to a similarly named AnotherExtension() extension function.

The key notion is that a class that is widely available should be stable and unchanging. Reliability is key for preventing too many bugs from creeping into your code. The different accessibility modifications such as sealed are intended to help prevent unexpected behavior. Of course, this doesn't by any stretch of the imagination mean that it prevents bugs completely.

# 6.2.3.3 Abstract

If a sealed class means it's not intended to be extended upon, an abstract is the opposite. An abstract is a class which is required to be extended. The abstract keyword is used to tell inheriting classes that there's a function they need to implement. If you forgot to implement a function that was marked as abstract, Unity 3D will remind you and throw an error.

# 6.2.3.3.1 A Basic Example

To inform another programmer or yourself that you need to implement a specific function, the abstract keyword is used. Setting up a class to inherit from helps you plan your classes and how the classes are intended to be used.

```
abstract class BaseCounter
{/*
    public int Counter;*/
    /*
    public abstract void IncrementCounter();
}
```