
Not Broken. The Zombie class, on the other hand, has an afterlife value that is decremented every time the TakeDamage() function is called.

Both work in similar ways, but the Zombie decrements the afterlife pool, while the TreasureChest only requires enough damage to be done in one hit to break. When the two programmers come together to collaborate, they might want to agree on some similar behaviors, and then agree on more generic names for the variables to build a base class.

## 6.14 Type Casting Again

When programmers use the word integral type, they mean things that can be numbered. For instance, a boolean can be converted from true and false to 1 and 0; note that this can be done by simply using int i = 0; and bool t = i; but it’s close. Try the following code in the Integrals project:

```
using UnityEngine;
using System.Collections;
public class CastingAgain : MonoBehaviour
{
    enum simpleEnum
    {
        a,
        b,
        c
    }
    //Use this for initialization
    void Start ()
    {
        simpleEnum MySimpleEnum = simpleEnum.b;
        int MyInt = MySimpleEnum as int;
        Debug.Log(MyInt);
    }
}
```

Create an enum type with enum simpleEnum { a, b, c }; and then create a variable for the simpleEnum called MySimpleEnum to store the simpleEnum.b value. In this case, simpleEnum.b is the second value of the enumerator.

As we try to cast MySimpleEnum as int; to MyInt, we get an error!

> "Assets/CastingAgain.cs(13,42): error CS0077: The 'as' operator cannot be used with a non-nullable value type 'int'"

The as operator can't be used for this because an int is not actually an enum. Therefore, we get a conflict here. We're trying to use the enum as though it were already an int, which it's not. There is a way to convert different types from one to another.

```
void Start ()
{
    simpleEnum MySimpleEnum = simpleEnum.b;
    int MyInt = (int)MySimpleEnum;
    Debug.Log(MyInt);
}
```

The line int MyInt = (int)MySimpleEnum; is using the explicit cast (int) to convert the MySimpleEnum into the int value. This isn't always possible, but in some cases, this will work when an explicit cast has been defined.

Here we get "1" in the Console when we run the game. Remember that numbering lists in C# starts at 0, so the second item in a list will be indexed at 1. Of course, not all explicit conversions work. For instance, you can't turn a Monster GameObject into a float value. Zombies aren't just numbers!

### 6.14.1 (<Type>) versus "as"

Here we've started to see a bit of a difference in type casting methods. This is the difference between (<Type>) and as problems that can actually come up during an interview process if you're trying to get a job as a programmer.

We should also note that some casting is also going on when we use float f = 1; where 1 is an int value, but it's accepted into a float f without any question. This is an implicit cast, or rather this is a cast that is accepted without any explicit cast operation. This also works for a double d = 1.0f; where 1.0f is a float value and d is a double.

The two different methods we can use are called prefix-casting and as-casting. Prefix casting is what the (int) is called; this is also referred to as an explicit cast operator. The as operator works a bit differently than the explicit cast operator.

```
using UnityEngine;
using System.Collections;
public class TypeCasting : MonoBehaviour
{
    class Humanoid
    {
    }
    class Zombie : Humanoid
    {
    }
    class Person : Humanoid
    {
    }
    //Use this for initialization
    void Start ()
    {
    }
    //Update is called once per frame
    void Update ()
    {
    }
}
```

Add in three classes: Humanoid, Zombie, and Person. Make the Zombie and Person inherit from the Humanoid class, and we'll be able to get started with our tutorial. Discovering the differences with as and (<Type>) is significant only once we start getting into the nitty-gritty of doing something with the results of the type casting.

```
//Use this for initialization
void Start ()
{
    Humanoid h = new Humanoid();
    Zombie z = h as Zombie;
    Debug.Log(z);
}
```

In our Start () function, we'll create a new Humanoid h, which will instantiate a new Humanoid type object identified by h. Then we'll create another object called z and assign h as Zombie to z. This assumes that the Humanoid is a Zombie type object. When we use Debug.Log(z), we get Null.

```
Null
UnityEngine.Debug:Log(Object)
TypeCasting:Start () (at Assets/TypeCasting.cs:16)
```

Compare this result to the following explicit cast operator. If we use the prefix system as in the following example code,

```
void Start () {
    Humanoid h = new Humanoid();
    Zombie x = (Zombie) h;
    Debug.Log(x);
}
```

we get a different result, this time an error:

```
InvalidCastException: Cannot cast from source type to destination type.
TypeCasting.Start () (at Assets/TypeCasting.cs:15)
```

This tells us that a type Humanoid cannot be converted to a type Zombie. This doesn't change when converting between a Person and a Zombie. To create an explicit cast, we need to implement a function to allow the cast to work.

```
void Start () {
    Person p = new Person();
    Zombie z = p as Zombie;
    Debug.Log(z);
}
```

As before, we get a similar error.

```
Assets/TypeCasting.cs(23,30): error CS0039: Cannot convert type 'TypeCasting.Person' to 'TypeCasting.Zombie' via a built-in conversion
```

We need to add some lines of code to allow us to do this conversion between Zombies and People, referring to Zombies as the zombie monster and People as in a human person.

You can imagine that this would happen quite a lot when playing a zombie game. C# is trying to make changes to the data to conform it so that it matches the type we're asking for it to be converted to. In some cases, the as operator is more appropriate than the prefix operator. A Null is much easier to deal with than an error. This conversion makes sense only when the types are incompatible if there is no conversion possible.

We could do this through ints and floats, no problem aside from losing numbers after a decimal. There are conversions available through C# but none has been made to convert a Humanoid to a Zombie. There should be some method made available to do so. The conversion work has been written for the built-in data types. The work has not yet been done to convert between a Person and a Zombie, so we shall do this.

### 6.14.2 User-Defined Type Conversion

First, let's modify the Humanoid, which has some hitpoints.

```
class Humanoid
{
    public int hitpoints;
}
```

This way we can have some significant meaning for converting between a Person and a Zombie. We'll assume zombies use negative hitpoints and a person has a positive number for hitpoints. Thanks to inheritance, we can safely assume that both the Person and the Zombie will have a hitpoints property when they derive from the Humanoid class.

Now we'll create a new function in the Person, so we can convert him into a Zombie.

```
class Person : Humanoid
{
    static public implicit operator Zombie(Person p)
    {
        Zombie z = new Zombie();
        z.hitpoints = p.hitpoints * -1;
        return z;
    }
}
```

With this we can see that we'll need to add a few new keywords. The keywords implicit and operator work together to allow us to use the Zombie cast when working with a Person type object. Now we can check what the hitpoints of a Person is if it was to be treated as a Zombie type object.

```
void Start ()
{
    Person p = new Person();
    p.hitpoints = 10;
    Zombie z = p as Zombie;
    Debug.Log(z.hitpoints);
}
```

Through the implicit keyword, we can quite nicely assign the Zombie z to the Person type. We're also allowed to do something very simple like the following code sample:

```
void Start ()
{
    Zombie z = new Person();
    Debug.Log(z);
}
```

This automatically assigns z a new Person() that is then implicitly converted to a Zombie on the assignment. Likewise, we can use a prefix conversion and get the same result by using an as operator.

```
void Start ()
{
    Person p = new Person();
    Zombie z = (Zombie)p;
    Debug.Log(z);
}
```

This seems like the most useful conversion; however, there's a simple problem. What if we expect only a very specific return type from the conversion?

### 6.14.3 Implicit versus Explicit Type Conversion

Explicit casts are used if there is a conversion that might end with some loss of data. Implicit casts assume that no data is lost while converting from one type to another. This can be seen when casting an int to a float. The int value 1 is the same as a float value 1.0, so an implicit cast infers that nothing is lost. In some edge cases, there can be data lost, so implicit casts are not perfect, though they are generally reliable.

### 6.14.4 Break

If break is not present, then the evaluation continues through the rest of the cases. This might be a bit confusing, but basically the switch jumps to the line where the corresponding case appears, and break stops the code evaluation and ends the switch statement. There are other uses for break, but we don't need to go into them right now.

Copy the Monster.cs from the enums project into the Assets directory for the current Integrals project. For using an enum in the switch, we need to use the full enum value for the case value.
