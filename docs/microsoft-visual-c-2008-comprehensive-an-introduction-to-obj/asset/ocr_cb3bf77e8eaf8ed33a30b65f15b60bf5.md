Figure 20-8 shows a Main() method that demonstrates that the method in Figure 20-7 works with arrays of diverse types that each hold a different number of elements. Figure 20-9 shows the output.

```
public static void Main()
{
    int[] intArray = { 3, 6, 9};
    double[] doubleArray = {4.5, 7.8, 12.2, 15.9};
    string[] stringArray = {"Andy", "Betsy", "Connie",
        "David", "Elaine", "Francis"};
    int firstInt;
    double firstDouble;
    string firstString;
    firstInt = DisplayArrayAndReturnFirstElement(intArray);
    firstDouble = DisplayArrayAndReturnFirstElement(doubleArray);
    firstString = DisplayArrayAndReturnFirstElement(stringArray);
    Console.WriteLine("The first elements were {0}, {1}, and {2}",
        firstInt, firstDouble, firstString);
}
```

Figure 20-8 Main() method that demonstrates using a method with multiple generic references

> NOTE The methods in Figures 20-7 and 20-8 are contained in a program named MultipleGenericReferencesDemo.cs on your Student Disk.

![](bbox=[0.02, 0.57, 0.55, 0.72])

Figure 20-9 Output of the method in Figure 20-8

> NOTE You probably would not want to use a generic method such as DisplayArrayAndReturnFirstElement() with many diverse types in a single professional program. The advantage to creating a generic method is that it can be used in different programs—one that handles ints, another that handles strings, and so on.

You can only declare a type parameter (such as T) once in the type parameter list, but the type parameter can appear any number of times in the method's parameter list. For example, the following is a valid method header:

```
public static void DisplayThreeItems<T>(T first, T second, T third)
```