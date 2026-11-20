has a limited range, from 0 to 255. I’ll just leave you with the idea that you could count up to 1023 on your 10 fingers if you used binary rather than decimal. Your fingers can be used to represent a 10-bit unsigned integer. The computer’s calculation capabilities used to be far more limited than they are today. An 8-bit game console made in the 1980s had a limited number of colors, 256 to be exact. This limitation was based on the number of bits that the processor could handle. The processor had a limited number of transistors which could be used at any one time. Shortly after, floating point co-processors were introduced, which had a much larger numeric range allowed, by having closer to 32 bits to work with.

In all of these cases, when you use a value type, that number is actually stored as 1s and 0s in your computer’s RAM. This should be considered remarkable. In the past you’d have to go through flaming hoops to store a value. Now you just type in float f = 3.1415926535; and you can measure the circumference of the galaxy accurately to within the width of a single atom.

What all these types have in common is that they are stored as a single element. Large values like double gigawatts = 12100000000.0 and double mint = 2.0 use the same amount of memory.

Your computer doesn’t assign one double or the other more space in memory. These types are referred to as primitive types. The only difference between an int and a float is the number of bits they use at a time, 8 and 32 respectively; doubles use 64 bits.

The string and object types differ a bit in how they are stored. These types are a composite of any number smaller elements. The bigger a string or object the bigger chunk of memory the computer opens to place that object or string. These are called reference types or sometimes called nullable types because C# doesn’t look to a single element in memory to get data from it.

We’ll explain nullable types in Section 4.4.1.2, but in short, a nullable type is a space in memory which is reserved for data that has yet to be fulfilled. Primitive or value types are commonly reserved and assigned at the same time. There are systems which allow this to be changed, but we’re getting ahead of ourselves for now.

In Unity 3D, a commonly used type is the Vector3. Vectors, in the math world, are directions in x, y, and z with length. Unity 3D uses vectors to keep track of a position in 3D space. The Vector3 type is a composite of three float variables. This means that a Vector3 is made up of different components. From this, we may infer that a Vector3 is a nullable type. Each float is labeled x, y, and z. However, unlike the primitive types the Vector3 needs to be instantiated. This means that you can’t simply use the following syntax:

```
int i = 0;//a valid initialization of an int.
Vector3 v1 = (x = 0, y = 0, z = 0);//not valid initialization.
Vector3 v2 = new Vector3();//this is how it’s done.
```

Nullable types need to be initialized; that is, they need some form of initial value. We’ll go into further detail on this later. It’s important to remember there are differences between types when they are being initialized. Later on, as you begin to create and use objects and variables it’ll be important to remember how to initialize the different variable types.

# 3.12.2 What We’ve Learned

There are many different forms which data can take. Each form is called a type. The different forms depend on how they are organized and how they are initialized. Reference or nullable types require some form of initial parameters before they can be used. Value or primitive types usually have an initial value when they are created.

When variables are declared, they are assigned a type. The type changes how the variable behaves and what values it’s allowed to store. As we move forward, remembering how types behave is important. C#, and many other C-like programming languages, has specific rules with how to deal with data of differing types.