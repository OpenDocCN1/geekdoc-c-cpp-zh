# 7.14 Generics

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

# 7.14.1 Generic Functions

Generics finally make sense now that we've looked at and used delegates and lambda expressions. Generics allow a function to adhere to the type-safe nature of C# but also allow you to pretend that it matters a little less. In the case of building a game involving a variety of monsters, we could quite readily use a system to organize various items we're using in our game. If we were to think in a world without generics, we'd have to make a few different systems for storing and categorizing items and monsters.

Generics are indicated by a function followed by an identifier to be used to indicate the type expected in the function.

# 7.14.1.1 A Basic Example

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
```