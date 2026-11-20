```
void UseDifferentFunctions()
{
    int a = 8;
    float b = 7f;
    int halfA = HalfInt(a);
    float halfB = HalfFloat(b);
    Debug.Log("halfA: " + halfA + " halfB: " + halfB);
} // halfA: 4 halfB: 3.5

int HalfInt(int a)
{
    return a / 2;
}

float HalfFloat(float a)
{
    return a / 2;
}
```

The function HalfInt() accepts an int and returns that int value divided by 2. HalfFloat() accepts a float value and returns a float that's half the value fed into its parameter.

What if we wanted to use the same function name for both? This would certainly make remembering the function's name a lot easier. The function name HalfValue() would be a lot easier to remember than HalfInt(), HalfFloat(), HalfDouble(), and anything else we might want to divide into two. We're actually allowed to do this quite easily using function overloading.

# 7.4.1.1 A Basic Example

```
void UseFunctionOverloading()
{
    int a = 8;
    float b = 7f;
    int halfA = HalfValue(a);/* */
    float halfB = HalfValue(b);/* */
    Debug.Log("halfA: " + halfA + " halfB: " + halfB);//
    // halfA: 4 halfB: 3.5
}/* */
int HalfValue(int i) // a is an int so it uses this version
{
    return i / 2; //
}/* */
float HalfValue(float f)
{
    return f / 2f;
}
```

This code might seem a bit awkward, given in our learning that once an identifier has been used, it can't be used again for a different purpose. In C# we're allowed to do this with functions. This is one of the few places this is allowed. In many cases the return value would be the same as to avoid unexpected return types from a similarly named function.