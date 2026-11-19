```
0 1 2 3 5 7 8
0.4 0.5 1.4 1.8 2.5 3.5 4.7
Atlanta Chicago Dallas Denver
```

Two template functions are defined in this program. The template function sort (lines 5–30) uses the type parameter T to specify the element type in an array. This function is identical to the selectionSort function except that the parameter double is replaced by a generic type T.

The template function printArray (lines 32–40) uses the type parameter T to specify the element type in an array. This function displays all the elements in the array to the console.

The main function invokes the sort function to sort an array of int, double, and string values (lines 45, 49, 53) and invokes the printArray function to display these arrays (lines 46, 50, 54).

> Tip
> When you define a generic function, it is better to start with a nongeneric function, debug and test it, and then convert it to a generic function.

# 12.8 Suppose you define the swap function as follows:

```
template<typename T>
void swap(T& var1, T& var2)
{
   T temp = var1;
   var1 = var2;
   var2 = temp;
}
```

What is wrong in the following code?

```
int main()
{
   int v1 = 1;
   int v2 = 2;
   swap(v1, v2);
   double d1 = 1;
   double d2 = 2;
   swap(d1, d2);
   swap(v1, d2);
   swap(1, 2);
   return 0;
}
```

# 12.4 Class Templates

You can define generic types for a class.

In the preceding sections, you defined template functions with type parameters for the function. You also can define template classes with type parameters for the class. The type parameters can be used everywhere in the class where a regular type appears.

Recall that the StackOfIntegers class, defined in Section 10.9, “Case Study: The StackOfInteger Class,” can be used to create a stack for int values. Here is a copy of the class with its UML class diagram, as shown in Figure 12.1a.