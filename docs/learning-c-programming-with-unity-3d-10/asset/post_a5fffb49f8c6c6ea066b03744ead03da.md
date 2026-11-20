
## 7.14 Generics

When you create a new data structure, you're creating a strict organization and naming of your new data. This begins to run into problems when you need to make small modifications to that structure to suit multiple tasks. As your project gets more complex, your data will become more complex as well.

Thankfully as of C# version 2.0, generics were included to make data flow a bit more easily. In Unity 3D, we used to doing casts with the following syntax where (float) takes the int 1 and converts it into the expected type to assign to f.

```
void Start ()
{
    float f = (float)1.0;
    Debug.Log(f);
}
```

Of course, this can be avoided if we start off with the correct type to assign by using 1.0f to indicate that we're using a 1.0 as a float and not a double. Although many conversions are automatic between int and float, for example, not all conversions can be done for you.

When faced with making different data structures for different needs, you'll end up with more and more new data types. This leads to more and more mismatching of data. New data types diminish your object's ability to inherit from other objects; therefore, we lose the power of an object oriented programming language.

All of the forms of data we create are based on the Object class, and as such we're able to use Object as a common ground to cast them from. However, we run into problems when casting incorrectly or not knowing what to cast a value to. This is the problem with type-safe programming languages; using an object is an unfortunate work-around to which we should have a better method, to ensure that we don't run into mismatching data.

There is a way to make your data more flexible, and to do this we need generic types.

### 7.14.1 Generic Functions

Generics finally make sense now that we've looked at and used delegates and lambda expressions. Generics allow a function to adhere to the type-safe nature of C# but also allow you to pretend that it matters a little less. In the case of building a game involving a variety of monsters, we could quite readily use a system to organize various items we're using in our game. If we were to think in a world without generics, we'd have to make a few different systems for storing and categorizing items and monsters.

Generics are indicated by a function followed by an identifier to be used to indicate the type expected in the function.

#### 7.14.1.1 A Basic Example

```
using UnityEngine;
using System.Collections;
public class Generics : MonoBehaviour
{
    public void log<T>(T thing)
    {
        string s = thing.ToString();
        Debug.Log(s);
    }
}
//Use this for initialization
void Start ()
{
    log(9);
    GameObject g = new GameObject("My name is mud");
    g.log(g);
}
//Update is called once per frame
void Update ()
{
}
}
```

The above code produces a nice log of what was put into it.

```
9
My name is mud (UnityEngine.GameObject)
```

We were able to use both an int and a GameObject in the log<T> function. The function log<T>(T thing), where T indicates a placeholder for a type, accepts both ints and GameObjects. Without the <T>, how would this work for various other data types? Let’s take a look at a simple alteration that would instantly create a great deal of additional work.

```
public void logInt(int thing) {
    string s = thing.ToString();
    Debug.Log(s);
}
```

Suppose we wrote a logInt for the int type; it might look something like the above code. In the Start() function, we could try to use the following statements:

```
void Start () {
    logInt(8);
    logInt(5.0);
}
```

The first logInt(8); would pass, however, 5.0 is a double and Unity 3D would quickly tell us we’re doing it wrong.

```
Assets/Generics.cs(19,17): error CS1502: The best overloaded method match for 'Generics.logInt(int)' has some invalid arguments
Assets/Generics.cs(19,17): error CS1503: Argument '#1' cannot convert 'double' expression to type 'int'
```

Okay, so logInt doesn’t like doubles mixed in with its ints; that’s fair enough; we should know not to mix types by now. Without generics we’d have to write a different function for every type that can be converted to a string and logged to the Console panel. To attempt this would be a huge waste of time, impractical at best. Thanks to <T> we don’t need to.

#### 7.14.1.2 Why T?

We use the identifier ‘T’ to denote a use of the type expected to be reused elsewhere in the function. This is just a convention and not a strict rule. We could break the convention and traditionally trained programmers’ brains by writing the same function again with another type identifier.

```
public void log<LOL>(LOL cat) {
    Debug.Log(cat.ToString());
}
```

This works just fine, but it's hardly appropriate. The T is purely a convention that has stuck around since it was first implemented. This is somewhat like how the for loop is always taught with for (int i; i < 10; i++); in this case, int i just seemed appropriate.

Therefore, in this case, generic type T seemed to match well. Unlike so much of mathematics, the letters we use in programming have much less intrinsic meaning. If this were not the case, then we'd need a whole lot more letters. Therefore, in the end, sticking to the convention T will make any other programmer more easily understand what you're trying to do.

The applied cases often require specific reasons in which no other solution could be found. Creating and assigning delegates like this are often avoided due to the uncommon nature of needing to write specific code for the same function call. However, that is the entire reason for the anonymous expressions for being in use.

On occasion, when you have several classes inheriting behaviors from one another, you'll want one class to react differently than other classes when a function is called. Showing a wooden stake through the heart of a vampire has a very different effect on a zombie. Calling the same OnStakedThroughHeart() function on both should result in different code being executed.

Normally, you'd just want to have both zombie and vampire use an interface which includes an OnStakedThroughHeart event; however, your player's character might not necessarily care into what monster he's pushing the pointy end of the stake, through. This is where the problem begins. The code running the player will probably not want to check for each type and decide what to do based on the different types encountered.

### 7.14.2 Making Use of Generic Functions

One benefit of a generic type is the fact that you can write your own types of data, vampires or zombies, to use as generic types. To begin with a simple example, we'll build a simple zombie class. After that we'll look at using a generic function to swap data between two variables. What should be a simple task then prove to be an interesting use of what we've learned so far. We'll start with the generic function and then observe how it can be used for more than one type of data.

```
public void swap<T>(ref T a, ref T b)
{
    T temp = b;
    b = a;
    a = temp;
}
```

Create a simple generic function in your code that looks like the above. We have a function called swap<T>, where T can be any sort of data. We use the ref T to indicate that we're making a reference to the data stored in the variable that's being used in the argument list directly, rather than making a copy of it. Then we make a T temp that holds onto the value of b. After that we tell b to take on the value stored at a. Then we tell a to take on the value that was stored locally in temp. Here's what the function looks like when in use.

```
// Use this for initialization
void Start ()
{
    int first = 1;
    int second = 2;
    Debug.Log(first);
    Debug.Log(second);
    swap(ref first, ref second);
    Debug.Log(first);
    Debug.Log(second);
}
```

This prints out 1 and 2 followed by 2 and then 1 after the swap has been applied. To explain what's going on here, first is assigned 1 and then second is assigned 2. From there we send their values to the Unity's Console panel to check their values; as expected we get a 1 followed by a 2. Then we apply swap(ref first, ref second); that swaps the values stored at first and second. When we log first and second to the Console again, the values return as 2 and 1. Without making any additional changes to the swap generic function, we're allowed to make some changes to the code in Start () and observe the same behavior with strings.

```
void Start ()
{
    string first = "one";
    string second = "two";
    Debug.Log(first);
    Debug.Log(second);
    swap(ref first, ref second);
    Debug.Log(first);
    Debug.Log(second);
}
```

This sends one and two followed by two and one to the Console, as you might expect. To make this more interesting, we'll create our own form of data.

```
public class zombie
{
    private string Name;//store the zombies name
    //constructor to assign a name on creation.
    public zombie(string name)
    {
        Name = name;
    }
    //override the ToString() command by
    //returning the zombies name instead of its type.
    public override string ToString()
    {
        return Name;
    }
}
```

Create a new zombie class that stores a Name variable. To do this, we'll want a constructor with a string argument to accept a zombie name. Then, to make the class return a more useful value when it's translated to a string, we'll override the ToString() function by returning the zombie's name instead of its type.

```
void Start ()
{
    zombie first = new zombie("stubbs");
    zombie second = new zombie("jackson");
    Debug.Log(first);
    Debug.Log(second);
    swap(ref first, ref second);
    Debug.Log(first);
    Debug.Log(second);
}
```

Now a simple modification to the Start () function, as in the above code, will print out stubbs and jackson, followed by jackson and stubbs in the Console panel. This brings up a few questions about how the <T> works. What happens when we mix data types?
