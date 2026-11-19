```
```cpp
int main()
{
    Circle c1();
    cout << c1.getRadius() << endl;
    return 0;
}
```
```

```
```cpp
int main()
{
    Circle c1(5);
    Circle c1(6);
    return 0;
}
```
```

# 9.7 What is wrong in the following code?

```
```cpp
class Circle
{
public:
    Circle()
    {
    }
    double radius = 1;
};
```
```

# 9.8 Which of the following statements is correct?

Circle c;
Circle c();

# 9.9 Suppose the following two are independent statements. Are they correct?

Circle c;
Circle c = Circle();

# 9.6 Separating Class Definition from Implementation

Separating class definition from class implementation makes the class easy to maintain.

C++ allows you to separate class definition from implementation. The class definition describes the contract of the class and the class implementation carries out the contract. The class definition simply lists all the data fields, constructor prototypes, and function prototypes. The class implementation implements the constructors and functions. The class definition and implementation may be in two separate files. Both files should have the same name but different extension names. The class definition file has an extension name .h (h means header) and the class implementation file the extension name .cpp. Listings 9.3 and 9.4 present the Circle class definition and implementation.

# LISTING 9.3 Circle.h

```
```cpp
1 class Circle
2 {
3 public:
4 // The radius of this circle
5 double radius;
6 // Construct a default circle object
7 Circle()
8 ```
```

![](bbox=[0.74, 0.535, 0.88, 0.65])