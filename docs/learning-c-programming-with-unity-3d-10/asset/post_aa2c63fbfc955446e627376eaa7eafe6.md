
```csharp
int INeedANumber(int number) {
    return number + 1;
}
```

If we were to modify the return value to number + 1 and run the previous example, we have 12 printed out to the Console panel. This would be the same as adding 4 and 8, or what is happening inside of the function 3 + 1 and 7 + 1.

### 6.3.4.2 Multiple Args

When you see functions without anything in parentheses, programmers say that the function takes no args. Or rather, the function doesn't need any arguments to do its work. We can expand upon this by adding another argument to our function. To tell C# what your two arguments are, you separate them with a comma and follow the same convention of type followed by identifier.

```csharp
void Start ()
{
    int val = INeedTwoNumbers(3, 7);
    print(val);
}

int INeedTwoNumbers (int a, int b)
{
    return a + b;
}
```

MonoDevelop automatically knows what your argument list looks like and pops up a helper to let you know what you add into the function for it to work. This function then takes the two arguments, adds them together, and then prints out the result to the Unity 3D's Console panel.

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_308_0.png)

Just for the sake of clarity, you're allowed to use any variety of types for your args. The only condition is that the final result needs to match the same type as the return value. In more simple terms, when the function is declared, its return type is set by the keyword used when it's declared.

This also includes data types which you've written. We'll take a look at that in a bit, but for now we'll use some data types we've already seen.

```csharp
int INeedTwoNumbers (int a, float b)
{
    return a * (int)b;
}
```

Mixing different types together can create some interesting effects, some of which might not be expected. We'll study the consequences of mixing types later on as we start to learn about type casting, but for now just observe how this behaves on your own and take some notes. To convert a float value to an int value, you precede the float with the number type you want to convert it to with (ToType) DifferentType, but we'll get into type conversions again later.

So far we've been returning the same data types going into the function; this doesn't have to be the case. A function that returns a boolean value doesn't need to accept booleans in its argument list.

```csharp
bool NumbersAreTheSame (int a, int b)
{
    bool ret;
    if (a == b) {
        ret = true;
    } else {
        ret = false;
    }
    return ret;
}
```

In this case, if both a and b are the same number, then the function returns true. If the two numbers are different, then the function returns false. This works well, but we can also shorten this code by a couple of lines if we use more than one return.

```csharp
bool NumbersAreTheSame (int a, int b)
{
    if (a == b) {
        return true;
    } else {
        return false;
    }
}
```

The return keyword can appear in more than one place. However, this can cause some problems. If we return a value based on only a limited case, then the compiler will catch this problem.

```csharp
bool NumbersAreTheSame (int a, int b)
{
    if (a == b)
    {
        return true;
    }
}
```

This example will cause an error stating the following:

> Assets/Example.cs(16,6): error CS0161: 'Example.NumbersAreTheSame(int, int)':
> not all code paths return a value

The rest of the possibilities need to have a return value. In terms of what Unity 3D expects, all paths of the code need to return a valid bool. The return value always needs to be fulfilled, otherwise the code will not compile.

### 6.3.4.3 Using Args

Doing all of these little changes repeatedly becomes troublesome, so they leave some things up to other people to change till they like the results. Each function in the Input class returns a unique value. We can observe these by looking at the results of Input.GetKey().

```csharp
void Update () {
    print (Input.GetKey(KeyCode.A));
}
```

Once you type in Input, a pop-up with the members of the Input class is shown. Among them is GetKey. Once you enter GetKey and add in the first parenthesis, another pop-up with a list of various inputs is shown. Choose the KeyCode.A. Many other input options are available, so feel free to experiment with them on your own.

To test this code out, run the game and watch the output in the Console panel. Hold down the “a” key on the keyboard and watch the false printout replaced with true when the key is down. Using the print() function to test things out one at a time is a simple way to check out what various functions do. Test out the various other keys found in the Input.GetKey() function.

```csharp
Vector3 Movement(float dist)
{
    Vector3 vec = Vector3.zero;
    if (Input.GetKey(KeyCode.A))
    {
        vec.x -= dist;
    }
    if (Input.GetKey(KeyCode.D))
    {
        vec.x += dist;
    }
    if (Input.GetKey(KeyCode.W))
    {
        vec.z += dist;
    }
    if (Input.GetKey(KeyCode.S))
    {
        vec.z -= dist;
    }
    return vec;
}
```

We should add an argument to the Movement() function. With this we'll add in a simple way to change a variable inside of the Movement() function and maintain the function's portability. Replace the 0.1f value with the name of the argument. This means that anything put into the function's argument list will be duplicated across each statement that uses it.

This means we need to pass in a parameter to the argument list in the Movement() function. We can test by entering a simple float, which is what the Movement() argument list expects.

```csharp
void Update()
{
    transform.position += Movement(0.2f);
}
```

This means we're just reducing the number of places a number is being typed. We want to make this number easier to edit and something that can be modified in the editor.

```csharp
using UnityEngine;
using System.Collections;
public class Example : MonoBehaviour
{
    public Vector3 pos = Vector3.zero;
    public float speed;
    //the rest of your code below...
```

Add in a public float so that the Inspector panel can see it. Then add the variable to the Movement()'s parameter list.

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_311_0.png)

Change the value for Delta in the Inspector panel and run the game. Now the WASD keys will move the cube around at a different speed, thanks to the use of a public variable. There are a few different ways to do the same thing. For instance, we could have ignored using the arguments and used Delta in place of Dist. However, this means that the function would rely on a line of code outside of the function to work. Everywhere you want to use the function, you'd have to write in a `public float Delta` statement at the class level.

## 6.3.5 Assignment Operators

Operators that fill variables with data are called assignment operators. We've been using `=` to assign a variable a value in the previous chapters. There are different types of assignment operators that have added functionality.

```csharp
void Update ()
{
    transform.position += new Vector3(0.1f, 0.0f, 0.0f);
}
```

Introduce the `+=` operator to the `Vector3`. When operators are used in pairs there are no spaces between them. The `+` operator adds two values together. The `=` operator assigns a value to a variable. If there was white space between the `+` and the `=`, this would raise a syntax error. The `+=` operator allows you to add two vectors together without having to use the original variable name again. This also works with single numbers. An `int MyInt += 1`, works just as well. Rather than having to

use pos.z = pos.z + 0.1f, you can use pos.z += 0.1f, which is less typing. If you run the code up above, then you’ll see your cube scooting off in the positive x direction.

### 6.3.5.1 A Basic Example

As we have seen with the ++ and the -- unary operators, the += operator and its negative version, the -=, work in a similar way. One important and easy-to-forget difference is the fact that the ++/-- works only on integer data types. The += and -= work on both integer and floating point data types.

```csharp
float f = 0;
void Update ()
{
    f += 0.25f;
    print(f);
}
```

In this example, the f variable will be incremented 0.25 with each update. In the code fragment above, this increase is something that cannot be done with an integer. This is similar to using f = f + 0.25f; though the += is a bit cleaner looking. The change is primarily aesthetic, and programmers are a fussy bunch, so the += is the preferred method to increment numbers.

A part of learning how to program is by decoding the meaning behind cryptic operators, and this is just one example. We’re sure to come across more mysterious operators, but if you take them in slowly and practice using them, you’ll learn them quickly.

```csharp
void Update ()
{
    transform.position += Movement();
}
Vector3 Movement ()
{
    return new Vector3(0.1f, 0.2f, 0.3f);
}
```

Rather than using a new Vector3 to add to the transform.position, we want to use a function. To make this work, the function has to have a Vector3 return type. For a function to return the type, we need to include the keyword return in the function.

This function is now a Vector3 value. Based on any external changes, the value returned can also change. This makes our function very flexible and much more practical. Again, the cube will scoot off to the x if you run this code. This and the previous examples are doing the exact same thing. Don’t forget that C# is case sensitive, so make sure the vec is named the same throughout the function.

```csharp
void Update ()
{
    transform.position += Movement(0.2f);
}
Vector3 Movement (float dist)
{
    Vector3 vec = Vector3.zero;
    if (Input.GetKey(KeyCode.A))
    {
        vec.x -= dist;
    }
    if (Input.GetKey(KeyCode.D))
    {
        vec.x += dist;
    }
```
