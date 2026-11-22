other constructors, the Number constructor shares its class name. This constructor takes a parameter of type T, although you also could write a constructor that takes no parameters or other types of parameters. In this example, the constructor body simply sets the value of Number’s data member, theNumber, to the value of the parameter n.

You can see in Figure 11-20 that the definition template<class T> also is required before the definition of the displayNumber() function, so as to identify the T in the class name, Number<T>. In this example, the displayNumber() function always displays “Number #” just before the value of theNumber. Even though T does not happen to be used within the body of this function, Number<T> is required in the function header to identify the function as a member of the Number<T> class. Remember that for displayNumber() to work correctly, the insertion operator must be defined for the class or type represented by T.

Figure 11-21 contains a main() function that declares three Number objects constructed using int, double, and char arguments, respectively. Figure 11-22 shows that the displayNumber() function can handle each argument and display it in the Number class format. Notice, in the last two displayed statements, that the class can even accommodate displaying a character as an integer (the ASCII or Unicode value for “K” is 75) and an integer as a character (65 is the ASCII or Unicode value for “A”).

```
int main()
{
    Number<int> anInt(65);
    Number<double> aDouble(3.46);
    Number<char> aChar("K");
    Number<int> anIntAsAnInt('K');
    Number<char> anIntAsAChar(65);
    anInt.displayNumber();
    aDouble.displayNumber();
    aChar.displayNumber();
    anIntAsAnInt.displayNumber();
    anIntAsAChar.displayNumber();
    return 0;
}
```

![](bbox=[0.53, 0.59, 0.96, 0.72])

Figure 11-21 A main() function instantiating three Number objects

Figure 11-22 Output of function in Figure 11-21

The Number class has been created here to help you understand how to create and use class templates. However, it is a stretch to imagine that a business would create the Number class as it stands. If you simply want to construct and display integer, doubles, and characters (and even your own class objects) preceded by “Number #”, a generic class is unnecessary, and it is too much trouble to create it. After all, each operation (construction and displaying) is already defined for these types, and it is simple to display “Number #” as part of a program. In this instance, creating the class template merely adds a layer of complexity to an otherwise simple task.