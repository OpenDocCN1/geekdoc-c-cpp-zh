```
int main()
{
   int a;
   double b;
   PhoneCall oneCall(4);
   PhoneCall anotherCall(6);
   PhoneCall c(0);
   a = findLargest(3, 5);
   b = findLargest(12.3, 5.7);
   c = findLargest(oneCall, anotherCall);
   cout << "The largest ones are " << endl << a <<
          endl << b << endl << c << endl;
   return 0;
}
```

Figure 11-5 (continued)

![](bbox=[0.21, 0.37, 0.54, 0.49])

Figure 11-6 Output of program in Figure 11-5

It is unlikely that you would need to write an application in which you find the largest of such diverse types as integers, doubles, and PhoneCalls. However, you might write separate applications in which you wanted to use the function template. The advantage to using the function template is that you can use one easy-to-remember function name no matter what type of arguments you need.

# # TTF TWO TRUTHS AND A LIE: USING MULTIPLE PARAMETERS IN FUNCTION TEMPLATES

Consider the following function template header:
`template <class T>
T function(T first, T second)`

Also assume the function subtracts 2 times first from 5 times second and returns the result.

+   1. No errors will be generated if the parameters first and second are both doubles.
+   2. The return type must be the same as the data type of first.
+   3. No errors will be generated if a programmer has created a class named Employee, and the parameters first and second are both Employee objects.

The lie is statement #2. If a programmer has created a class named Employee, the parameters first and second can both be Employee objects if all of the operations in the function (multiplication and subtraction) have been defined for Employee objects.