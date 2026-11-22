For example, consider a very simple Number class that has one data member which can hold any number, a constructor that takes an argument, and a displayNumber( ) function. The class template definition is shown in Figure 11-19.

```
template<class T>
class Number
{
    private:
        T theNumber;
    public:
        Number(T n);
        void displayNumber( );
    };
    // function implementations go here
    // - more about this in the next section
```

Figure 11-19 The Number class definition

The class in Figure 11-19 is named Number. Its private data member, theNumber, may be of any type; in other words, theNumber is parameterized. If T stands for double, that is, if theNumber becomes a double, then the Number( ) constructor takes a double parameter. If T stands for int, then theNumber is an int and Number( ) takes an integer. If you have developed a class for a more complicated number, for example a Fraction class, then theNumber can become a Fraction and the constructor requires a Fraction.

Within a program, you can instantiate objects that possess the class template type. You add the desired type to the current class instantiation by placing the type’s name between angle brackets following the generic class name. For example, if you want an object named myValue to be of type Number, and you want myValue to hold an integer with value 25 (that is, you want to pass 25 to the constructor), your declaration is:

```
Number<int> myValue(25);
```

To use the Number class member displayNumber( ) function with the myValue object, you add the dot operator, just as you would with an instantiation of any other class:

```
myValue.displayNumber( );
```

If you instantiate another Number object with a double, the display( ) function is called in exactly the same way:

```
Number<double> yourValue(3.46);
yourValue.displayNumber( );
```

An object of type Number might “really” be an int, double, or any other type behind the scenes. The advantage of using a class template to work with these values lies in your ability to use the Number class functions with data of any type. When you need to write similar functions to display or use data of several different types, it makes sense to create a class template.