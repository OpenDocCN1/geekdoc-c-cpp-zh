```
HoldVarType<string> holdStr;
holdStr.SetValue("Sample string");
cout << "The value stored is: " << holdStr.GetValue() << endl;
```

Thus, the template class defines a pattern for classes and helps implement that pattern on different data types that the template may be instantiated with.

> **Tip**
> 
> Template classes can be instantiated with types other than simple ones like `int` or classes supplied by the Standard Template Library. You can instantiate a template by using a class that you define. For example, when you add code that defines the template class `HoldVarType` to Listing 9.1 in Lesson 9, you can instantiate the template for the class `Human` by appending the following code to `main()`:
> 
> ```cpp
> HoldVarType<Human> holdHuman;
> holdHuman.SetValue(firstMan);
> holdHuman.GetValue().IntroduceSelf();
> ```

# Declaring Templates with Multiple Parameters

You can expand the template parameter list to declare multiple parameters, separated by commas. So, if you want to declare a generic class that holds a pair of objects that can be of different types, you can do so by using the construct shown in the following example (which displays a template class with two template parameters):

```
template <typename T1, typename T2>
class HoldsPair
{
private:
  T1 value1;
  T2 value2;

public:
  // Constructor that initializes member variables
  HoldsPair(const T1& val1, const T2& val2)
  {
    value1 = val1;
    value2 = val2;
  };

  // ... Other member functions
};
```

In this example, the class HoldsPair accepts two template parameters named T1 and T2. You can use this class to hold two objects of the same type or of different types, as you can see