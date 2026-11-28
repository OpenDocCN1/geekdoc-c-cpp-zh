
## More Math

### In a Nutshell

- Division with integer types uses integer division. This means you won't get fractional or decimal results, just the integer part of the result.
- Casting can convert one type to another type. Many types are implicitly cast from narrow types to wider types. Wider types can be explicitly cast to certain narrower types using the type you want in parentheses in front: `float a = (float)3.4445;`
- Division by zero causes an error (Chapter 29) to be thrown for integer types, and results in infinity for floating point types.
- NaN, PositiveInfinity, and NegativeInfinity are defined for the `float` and `double` types (float.NaN or double.PositiveInfinity, for example).
- MaxValue and MinValue are defined for essentially all of the numeric types, which indicate the maximum and minimum values that a particular type can contain.
- pi and e are defined in the Math class, and can be accessed like this: `float area = Math.PI * radius * radius;`
- Mathematical operations can result in numbers that go beyond the range of the type the value is being stored in. For integral types, this results in truncation (and wrapping around) while for floating point types, it results in PositiveInfinity or NegativeInfinity.
- You can use the increment and decrement operators (++ and --) to add one or subtract one from a variable. For example, after the following, a will contain a value of 4: `int a = 3; a++;`

Here we are, back at more math. There's so much math that computers can do—in fact, it is all computers can do. This will be our last chapter that focuses purely on math. We'll soon move on to much cooler things.

But there are still quite a few things we need to discuss. The things we're going to talk about in this chapter are not very closely related to each other. Each section is its own thing. This means that if you already know and understand one topic, you can just jump down to the next.

Here are the basic things we're going to discuss in this chapter. We'll start by talking about doing division with integers ("integer division") and an interesting problem that comes up when we do that. We'll then talk about converting one type of data to another (called typecasting or simply casting). Next we'll talk about dividing by zero, and what happens in C# when you attempt this. We'll then talk about a few cool special numbers in C#, like infinity, NaN, the number e, and π. Then we'll take a look at overflow and underflow, and finish up with a cool and frequently used feature: incrementing and decrementing.

It's probably not required to read all of this if you're in a rush, but don't skip the section on casting or the section on incrementing and decrementing. You'll regret it if you do. I promise!

There's a lot to learn here. Don't worry if you don't catch it all your first time. You can always come back later on, and in fact, having some experience behind you will probably make it make that much more sense, too.

## Integer Division

Let's start this section off with an experiment to help illustrate what's going on. In your head, figure out what 7 / 2 is. Got it? No really, don't just skip this. Get an answer in your head. Got it for real this time? Good. Your answer was probably 3.5, or maybe 3 remainder 1. Both are correct.

Now go into C#, and write the following, and see what ends up in result:

```
int a = 7;
int b = 2;
int result = a / b;
Console.WriteLine(result);
```

The computer thinks it is 3! Not 3.5, or 3 remainder 1. What we're doing isn't the normal division you learned in elementary school, but rather, a thing called integer division. In integer division, there's no such thing as fractional numbers.

Integer division works by taking only the integer part of the result, leaving off any fractional or decimal part. This is true no matter how close it is to the next higher number. For example, 99 / 100 is 0, even though from a math standpoint, it is 0.99, which is really close to 1.

Integer division is at work when you do division with any of the integral data types, but it does not apply with floating point types.

For comparison purposes, check out the following piece of code:

```
int a = 7;
int b = 2;
int c = a / b; // results in 3. Uses integer division.
```

```
float d = 7.0f;
float e = 2.0f;
float f = d / e; // results in 3.5. Uses "regular" floating point division.
```

This gets especially tricky when you mix different data types like this:

```
int a = 7;
int b = 2;
float c = 4;
float d = 3;
float result = a / b + c / d;
```

Here, the a / b part becomes 3 (like before), but the c / d part does floating point division (the normal division) and gives us 1.33333. Adding the two gives us 4.33333.

It is important to keep in mind that integer types will always try to do integer division. It can easily mess you up, but there are also plenty of times you can use it to your advantage. You just need to remember that it is happening.

If you don't want integer division, you'll need to convert the values to floating point values, as we'll discuss in the next section.

## Working with Different Types and Casting

Typically, when you do math with two things that have the same type (adding two ints for example) the result is the same type as the things you started with. But what if you do math with two different types? For example, what if you add an int with a long? The computer basically only knows how to do math on two things with the same type. So to get around this problem, types can be changed to different types on the fly to allow the operation to be done. This conversion is called typecasting or simply casting.

There are two types of casting in C#. One is implicit casting, meaning it happens for you, without you having to say so, while the other is explicit casting, meaning you have to indicate that you want to do it, or it won't happen.

Generally speaking, implicit casting happens for you whenever you go from a narrower type to a wider type. This is called a widening conversion, and it is the kind of conversion that doesn't result in any loss of information. To help explain, remember that an int uses 32 bits, while a long uses 64 bits. Because of this, the long type can hold all values that the int type can handle plus a whole lot more. Because of this, we say that the int type is narrower, and the long type is wider. C# will happily cast the narrower int to the wider long when it sees a need, without having to be told. (It will implicitly cast from int to long.)

So for instance, you can do the following:

```
int a = 4494;
long b = 28444048039;
long sum = a + b;
```

When you do the adding, it will take the value in a and turn it into a long and add it to b.

This is a widening conversion. There's no risk of losing information because the wider type (like a long) can always contain any value of the narrower type (like the int). Because there's no risk of losing data, the conversion is safe to do, and will typically happen for you.

Floating point types are considered wider than integral types, so when there's a need, C# will convert integral types to floating point types. For example:

```
int a = 7;
float b = 2; // this converts the integer value 2 to the floating point value 2.0

// The value inside of 'a' will get converted to the float type before it is used in
// the division here. Interestingly, since the division is done with two float types,
// we will use floating point division instead of integer division.
float result = a / b;
```

On the other hand, there are also times that we will want to change from a wider type to a narrower type. This is done with an explicit cast, meaning we need to actually state, “Hey, I want to turn this type into another type.” Explicit casts usually turn a value from a wider type into a narrower type, and because of that, it could mean a loss of data.

To do an explicit cast, you simply put the type you want to convert to in parentheses in front of the value you want to convert. For instance, look at this example, which turns a long into an int:

```
long a = 3;
int b = (int)a;
```

Casting doesn't just magically convert anything to anything else. Not all types can be converted to other types. It has its limitations. The compiler will give you an error if you are trying to do an explicit cast to something that it can’t do. I should probably remind you that if you’re trying to cast from one thing to another, and the compiler won’t allow it, there’s a possibility that one of the Convert.ToWhatever() methods discussed in Chapter 8 will do what you need.

Casting is considered an operator (the conversion operator) like addition or multiplication, and fits into the order of operations. It will be done after parentheses, but before the arithmetic operators (+, -, *, /, and %). For example, if you have the following code:

```
float result = (float)(3.0/5.0) + 1;
```

The following will happen:

- 1. The stuff in parentheses will be done first, taking 3.0 and dividing it by 5.0 to get 0.6 as a double.
- 2. The conversion/casting will be done next, turning the 0.6 as a double into a 0.6 as a float.
- 3. In preparation for doing addition with a 0.6 as a float, and a 1 as an integer, the 1 will be implicitly cast to a float.
- 4. Addition will be done with the 0.6 as a float and the 1.0 as a float, resulting in 1.6 as a float.
- 5. The 1.6 as a float will be assigned back into the result variable.

### Try It Out!

### Casting and Order of Operations.

Using the above as an example, outline the process that will be done with the following statements:

- double a = 1.0 + 1 + 1.0f;
- int x = (int)(7 + 3.0 / 4.0 * 2);
- Console.WriteLine((1 + 1) / 2 + 3 % 3);

If this is confusing, try putting the code into Visual Studio and running it. You can try breaking out parts of it into different lines and debug it if you want. (Chapter 44 discusses debugging in depth.)

## Division by Zero

You probably remember from math class that you can’t divide by zero. It doesn’t make sense mathematically. Bad things happen. You rip holes in the fabric of space-time, sucking you into a vortex of eternal doom, where you’re forced to turn trees into toothpicks using nothing but one of those plastic sporks that you get at fast food restaurants.
