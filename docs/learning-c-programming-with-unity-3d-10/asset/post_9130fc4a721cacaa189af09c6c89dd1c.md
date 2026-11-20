
Looking at the Assembly Browser again, we can see that there are two Vector3() functions under the Vector3 class. The constructors are named the same as the class. There's always going to be an assumed () version, with no parameters for construction. After that, there can be any number of alternative constructors. In this case, there are two additional constructors created for Vector3().

We should also note that float is another name for single, as seen in the Assembly Browser. The word double, which we've mentioned in Section 4.5, has twice the amount of space in memory to store a value than a single; a single is a 32-bit floating point, and a double is a 64-bit floating point value. More on that when we cover how numbers are stored.

We can add information, or parameters, when initializing a new Vector3 type variable. Parameters, also known as arguments, are values that have been added to the parenthesis of a function. The different parameters are setting variables within the class we're instantiating. Inside of a Vector3, there is an x, y, and a z variable. Like the variables we've been using, like SomeInt, Vector3 is a class that has its own variables. When using parameters, we can get some guides from our integrated development environment (IDE).

If you look at the top right of the pop up, you'll see some indicators, you'll see an up and down triangle before and after a '1 of 3'. The indicator numbers the different ways a Vector3 can be created. The up and down arrow keys on your keyboard will change which methods we can use to create a Vector3 class. The third one down has a float x, y, and z in the argument list for the Vector3 type. This is related to the class's constructor.

```csharp
// Use this for initialization
void Start()
{
    Vector3 vector = new Vector3()
}
```

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_209_0.png)

```csharp
// Update is called once per frame
void Update()
{
}
```

After the first parenthesis is entered, a pop-up will inform you what parameters you can use to initialize the Vector3 we're creating. This information comes from the UnityEngine.dll we looked at earlier. As you fill in each parameter, you need to fill it with a comma to move to the next parameter. You should use the up and down arrows to switch between constructor options. The second option requires only an x and a y; this leaves the z automatically set to 0. As we start using other classes that need different initialization parameters, it's useful to know what sort of options we have available.

To use the vector we created, we'll assign the object in Unity's Transform, in the Position component, to the vector variable we just assigned. This assignment will move the object to the assigned Vector3 position. We'll go into further detail on how to know what a component expects when assigning a variable when we start to explore the classes that Unity 3D has written for us.

```csharp
void Start ()
{
    Vector3 vector = new Vector3(1, 2, 3);
    transform.position = vector;
}
```

When this class is attached to the Main Camera in the scene and the Play in the Editor button is pressed, we will see the following in Unity 3D. Notice entries for Position in Transform roll out in Inspector.

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_210_0.png)

The declaration and initialization of a new vector requires an extra step. For instance, this situation can be translated into English as follows: “I’m making a new Vector3, and I’m naming it to vector. Then I’m assigning the x, y, and z to 1, 2, and 3. Then, I’m setting the position in the Transform component to “vector.” Likewise, the shorter version could simply be “I’m setting the Position in the Transform component to a Vector3, with x, y, and z set to 1.0f, 2.0f, and 3.0f.”

NOTE: Natural language programming, like the English translation above, has been tried before. However, the compiler’s job would be both to interpret and translate English into byte code, and this has proven to be quite tricky. Interpretation of English is part intuition and part assumption. Neither of these abilities can be easily programmed into software to work consistently and perfectly predictably.

Various ways to program computers using different formatting options to make code more human readable have been tried many times. In the end, the formatting almost always ends up using more and more keywords, which restrains the programmer, by taking away the options and freedoms that are allowed when fewer rules are applied.

You can also use an initialized vector without assigning it to a variable name first. This is perfectly valid; when Position in the object’s Transform component is set, it’s automatically assigned a Vector3 that’s created just for the position.

```csharp
void Start ()
{
    transform.position = new Vector3(1, 2, 3);
}
```

Once a new class has been initialized, you can modify the individual variables found inside of the Vector3 class. A variable found in a class is referred to as a member variable of the class. We’ll go into more detail in Section 6.3.2 about what sort of variables and functions can be found in a class that Unity 3D has written for your benefit. To change one of these variables inside of a class, you simply need to assign it a value like any other variable.

There's an interesting difference here. An f has been used: the 1.0f is assigned to the x member of vector. This informs the compiler that we're assigning a float type number to vector.x and not a double. By default, any number with a decimal with no special designation is assumed to be a double number type. We'll dive into the significance of the difference later on. To tell Unity 3D we're assigning a float to the x member of vector, we need to add the suffix f after the number. This changes the number's type to float. This is related to type casting, which we will cover in Section 6.5.3. We can also assign POD as an object.

```csharp
int i = new int();
Debug.Log(i);
```

Adding this after the previous code block, we'll get 0 sent to the Unity 3D Console panel. We don't need to do things like this for all data types, but it's interesting to see that it's possible. Most data types can be initialized in this way. There are some tricky constructors, like string, which need some additional work for us, to understand the parameter list. The details here will have to wait till Section 6.4 in the book.

### 5.4.4 What We've Learned

The example in this section sets the x of the vector to 1.0; the y and the z are left at 0.0; however, the values for y and z were assigned by C# when the class was first initialized. Setting variables in the class is controlled by how the class was written. The visibility of the variables in the Vector3 class is determined in the same fashion as we declare variables in classes that we have written ourselves. We can make changes to the x, y, and z float variables in the Vector3 class because of their public declaration.

Each nuance and use of the C# language takes some time to get used to. When certain tasks are shortened into easier-to-write code, the code ends up being harder to read. However, most of the harder tasks often have a commonly used format. These shorthand formats are sometimes called idioms.

Idioms in English do not often make the most sense when logically analyzed, but they do have specific meanings. Much like in English, programming idioms might not make sense when you look at them, but they do have a specific meaning when in use. As we make further progress, you'll be introduced to some of the more commonly used idioms in C#.

## 5.5 Static

The static keyword is a keyword that ties all instances of a class together. This allows all instances of a class to share a common variable or function. When you see static next to a function, this means you don't need to make a new instance of the class to use it. Because static functions and variables are class-wide, we access them in a slightly different way than an instance of a variable or function.

There is a static function found inside of Input called GetKey(), which we will use. The last keyword is bool, after public and static. We've seen bool before, but this is used as a return type. When we write our own functions, we'll also include our own return type, but just so you know, return types are not limited to bool. Functions can return any data type, and now we'll take a look at how this all works.
