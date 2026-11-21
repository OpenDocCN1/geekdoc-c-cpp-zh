+   1. Generic methods can be overloaded as long as you use different type parameter names in each version.
+   2. When you overload generic methods, you risk creating ambiguous method cells, just as you do when you overload nongeneric messages.
+   3. You can overload a generic method with a nongeneric one, even if they have the same number of parameters.

# UNDERSTANDING THE NEED FOR TYPE CONSTRAINTS AND HOW TO USE THEM

Suppose you want to create a generic method named FindLargest() that finds the largest of three values. You might first code the integer version, as shown in Figure 20-15. The method accepts three integer parameters. If the first is larger than the second, the first is stored in a variable named largest; otherwise, the second one is stored there. Then, if the third parameter is larger than largest, its value replaces the value stored in largest.

```
public static int FindLargest(int val1, int val2, int val3)
{
   int largest;
   if(val1 > val2)
      largest = val1;
   else
      largest = val2;
   if(val3 > largest)
      largest = val3;
   return largest;
}
```

Figure 20-15 FindLargest() method that compares three ints

After you test the FindLargest() method by writing a program that calls it using three integer arguments and verifying that the largest value is displayed, you might want to generalize the method to accept any parameter type. You could replace all the instances of int with a generic type, as shown in Figure 20-16. Although this approach seems reasonable, the method in Figure 20-16 does not compile. Figure 20-17 shows the compiler error messages.