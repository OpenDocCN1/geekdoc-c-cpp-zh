# 7.4.3 Different Signatures

So far, we've used a single parameter for the above examples. This doesn't need to be the case. We're allowed to use as many different parameters as we require.

```
public static int Overloaded()
{
    return 1;
}
public static int Overloaded(int a)
{
    return a + 1;
}
public static float Overloaded(int a, float b)
{
    return a / b;
}
public void UseOverloads()
{
    int a = Overloaded();
    int b = Overloaded(1);
    float c = Overloaded(1, 3f);
    Debug.Log("a: " + a + " b: " + b + " c: " + c);
}
```

The above code uses no parameters in the first version of the function Overloaded(); this is followed by a single int, and then we're using an int and a float. However, all three of these have return values. Can we do the same with the ref and out as well? Let's add the following code to the versions of the above-mentioned functions and see what happens next.

```
public static void Overloaded(int a, ref float b)
{
    b = (float)a / 3;
}
```

It's important to remember that there are two Overloaded functions that start with int and use a float.

```
float d = 7; /* initialized to 7 */
Overloaded(3, d); /* doesn't use ref in signature */
Debug.Log("d: " + d); /* doesn't change from initialized version */
// / d: 7
Overloaded(3, ref d); /* this one uses ref which is a different signature */
Debug.Log("d: " + d); /* d has been modified by ref */
// / d: 1 /* prints 1 since it's been modified 3/3 */
```

An int followed by a float will use a different version of the Overloaded function than an int and a ref float.

```
public static double staticDouble;
public static void Overloaded(double d)
{
    staticDouble = d;
}
```