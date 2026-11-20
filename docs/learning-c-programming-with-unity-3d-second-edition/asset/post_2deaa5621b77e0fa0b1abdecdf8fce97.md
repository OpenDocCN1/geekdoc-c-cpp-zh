
## 6.20.4 What We've Learned

There's still a bit left to go over with numbers, but we'll leave off here for now. A CPU is a collection of transistors. The computer interprets the signal coming from each transistor as a switch which is either on or off.

Computers collect these transistors into groups to accomplish common tasks. A floating point unit (FPU) is a collection of transistors grouped together to assist in floating point number processing. A graphics processing unit (GPU) is a variety of different groups of transistors specifically used to compute computer graphics.

These groups of transistors are built with highly complex designs. Their organization was designed by software to accomplish their task quickly. Software was used to build the hardware designed to run more software. It all sounds a bit of catch-22, but at least we have some historic reference where all of this comes from.

## 6.21 Types and Operators

Most of the operators we've been using compare equally. This works just fine when dealing with numbers. However, we can use operators on types that are not numbers, but which comparative operators can we use?

For number types, we can use relational operators. This affords us the ability to set booleans by using greater than >, less than <, greater than or equal to >=, and less than or equal to <=. All of these operators produce a boolean result.

```csharp
float a = 1.0f;
float b = 3.0f;
bool c = a > b; // false
bool d = a < b; // true
```

```csharp
Debug.Log("c: " + c + " d: " + d);
```

As you might imagine, math operators such as + add, subtract -, multiply *, divide / and modulo % work on any number type data. However, we can also use the + on the string type.

```csharp
string a = "hello, ";
string b = "world.";
string c = a + b;
```

```csharp
Debug.Log("c: " + c);
```

In the fragment shown string c is assigned a + b. When sent to the Unity console we get "hello, world." Printed from the Debug.Log() function. Some other things we can do with strings are comparisons.

```csharp
string a = "hello, ";
string b = "world.";
bool c = a == b; // false
bool d = a == "world."; // true
bool e = a == "hello, "; // false
bool f = a != b; // true
string g = a + b; // hello, world.
```

where c is assigned (a == b), we get false. Likewise, we can use numbers and compare their values as well. We can also use the not equal != operator on strings in the assignment for f. The comparative operator ==, or not equal operator, works on strings as well as numbers. Knowing which operators takes a bit of intuition, but it's important to experiment and learn how types interact with one another. Another system in which a string could be used is in a switch statement.

```csharp
string a = "hello";
switch (a)
{
    case "hello":
        Debug.Log("a was hello");
        break;
    case "world":
        Debug.Log("a was world");
        break;
    default:
        break;
}
```

In a switch statement the input value is compared against each case. In the code fragment before we used d = a == "hello"; where d was assigned true. In a switch statement the value that proves true will get executed. In the switch statement here we'll get Debug.Log("a was hello"); to execute.

### 6.2.1.1 GetType()

We can also compare data types. This becomes more important later when we start creating our own data types. To know how this works, we can use the data types that are already available in C#.

```csharp
int a = 7;
string b = "hello";
bool c = a.GetType() == b.GetType();
Debug.Log("a and b are the same type?" + c);
// "a and b are the same type? False"
```

The built-in types in C# have a function called GetType() which allows us to check against what type of data each variable is. In this case, int a is a System.Int32 which is not the same as a System.String.

```csharp
int a = 7;
string b = "7";
bool c = a.ToString() == b;
Debug.Log("a as a string is the same as b?" + c);
// "a as a string is the same as b? True"
```

Even though we have two different types here, we can convert an int to a string by using the ToString() function in the Int32 data class. Here we've got an int 7 and we're comparing it to the string "7"; when the int is converted to a string, the comparison results in True.

```csharp
int a = 7;
float b = 7.0f;
bool c = a == b;
Debug.Log("int a == float b? " + c);
// "int a == float b? True"
```

Dissimilar numeric values can also be compared so long as there's no imprecision of the value with a decimal point. An int 7 and a float 7.0f are still equal.

### 6.21.2 More Type Casting

We can compare ints and floats without conversion. This works because C# will convert the int to a float implicitly before the comparison is made. However, C# does know that they are different types.

```csharp
int a = 7;
float b = 7.9f;
bool c = a == b; // false
bool d = a == (int)b;
Debug.Log("c: " + c + " d: " + d);
// c: False d: True
```

We can force the cast using the (int) on b that was assigned 7.9f, which we know is clearly greater than 7. However, when we cast float 7.9f to an int, we lose the numbers following the decimal. This makes the cast version of the comparison true.

Can we cast a string to a number data type?

```csharp
int a = 7;
string b = "7";
bool c = a == (int)b;
// Cannot convert type 'string' to 'int'
```

No, there's no built-in method to allow us to change a string data type into an int or any other number type. Therefore, type conversion has limitations. However, don't let this get in your way. Comparing values should used with like types to begin with. What else can we compare?

```csharp
GameObject a = GameObject.CreatePrimitive(PrimitiveType.Capsule);
GameObject b = GameObject.CreatePrimitive(PrimitiveType.Capsule);
bool c = a == b;
Debug.Log("GameObjects a == b? " + c);
// GameObjects a == b? False
```

What is being compared here? Well, these are two different objects in the scene. Even though they share a good number of attributes, they are not the same object. A clear way to compare two instances of a game object is to use the following fragment:

```csharp
int a_InstanceID = a.GetInstanceID();
int b_InstanceID = b.GetInstanceID();
Debug.Log("a_InstanceID: " + a_InstanceID);
// a_InstanceID: -2500
// though the number itself will change every time you run the game
Debug.Log("b_InstanceID: " + b_InstanceID);
// b_InstanceID: -2510
// though the number itself will change every time you run the game
Debug.Log("GameObjects a_InstanceID == b_InstanceID? " + c);
// GameObjects a_InstanceID == b_InstanceID? False
```

Here we're being more specific as to what we're comparing. If every object in the scene has a unique instance ID, then we're going to more clearly debug and test what's being compared when we need to check objects in the scene for matches. When we compare objects in the scene, which don't have a clear comparison, there's usually a method to allow us to make a more readable difference between objects.

```csharp
GameObject a = GameObject.CreatePrimitive(PrimitiveType.Capsule);
GameObject b;
b = a;
bool c = a == b;
Debug.Log("GameObject a == b? " + c);
// GameObject a == b? True
```

In this case, yes, they are the same object, so the behavior is correct. However, again we should do the following to ensure that we're comparing something more easily debugged.

```csharp
GameObject gameObject = GameObject.CreatePrimitive(PrimitiveType.Capsule);
int a = gameObject.GetInstanceID();
int b;
b = a;
bool c = a == b;
Debug.Log("InstanceIDs a == b? " + c);
// InstanceIDs a == b? True
```

It's always important to understand what our code is doing. Comparing types between one another is useful for a multitude of situations. Checking for projectile types on targets, puzzle pieces types, or specific environment props.

In the case where we are looking to see if they are GameObjects, we'd need to check for type. This means that we can make sure that we're looking for GameObjects. To do this, we need to check if one object's type matches another object's type.

```csharp
GameObject a = GameObject.CreatePrimitive(PrimitiveType.Capsule);
GameObject b = GameObject.CreatePrimitive(PrimitiveType.Capsule);
Type aType = a.GetType();
Type bType = b.GetType();
bool c = aType == bType;
Debug.Log("c = " + bType + " bType: " + bType + " aType == bType? " + c);
// cType: UnityEngine.GameObject bType: UnityEngine.GameObject aType == bType? True
```

There is a very important difference here. We're starting with two GameObjects. This allows us many more options than an int type. GameObjects may have many components or scripts attached for more specific comparisons.

```csharp
GameObject a = GameObject.CreatePrimitive(PrimitiveType.Capsule);
a.AddComponent<ZombieComponent>();
// check if the GameObject is a zombie by looking for the attached zombie component
Component c = a.GetComponent<ZombieComponent>();
Type cType = c.GetType();
Type b = typeof(ZombieComponent);
bool d = b == c;
Debug.Log("b type: " + b + " c type: " + c + " b == c? " + d);
```

Using AddComponent() we attach a ZombieComponent: MonoBehaviour to the instance of a GameObject when the game is started. To follow up we then ask the GameObject if it has a ZombieComponent attached using the GetComponent() function. Then we check the type of the component and compare it to the typeof(ZombieComponent) and we get True.

In Unity 3D when collisions occur between game objects that have physics components attached, the OnCollisionEnter() event will provide the GameObjects that are involved in the collision. To discover what hit the GameObject you use the same GetComponent() and take action based on the presence of specific attached scripts. The significant take-away here is the fact that the type of data in memory has a type, rather, a form or shape that each data has in the computer's memory.

We've come to expect the names of some objects are what we have written them as. When we write the type of an int to the console with Debug.

```csharp
System.Int32 a = 1;
int b = 3;
bool c = a.GetType() == b.GetType();
Debug.Log("a == b? " + c);
// "a == b? True"
```

```csharp
System.Single d = 1.0f;
float e = 3.0f;
bool f = d.GetType() == e.GetType();
Debug.Log("d == e? " + f);
// "d == e? True"
```

The fragment is showing that the System.Int32 and int are equivalent types. So too are the System.Single and the float. These certainly act the same, but how are they being created with different names to define the same type?
