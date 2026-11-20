The following code fragment would exercise the new operator function for addition:

```
```cpp
Length len1 = Length(6, 9);
Length len2 = Length(7, 8);
Console::WriteLine(L"{0} plus {1} is {2}", len1, len2, len1+len2);
```
```

The last argument to the WriteLine() function is the sum of two Length objects, so this will invoke the operator+() function. The result will be a new Length object for which the compiler will arrange to call the ToString() function, so the last statement is really the following:

```
```cpp
Console::WriteLine(L"{0} plus {1} is {2}", len1, len2,
                       len1.operator+(len2).ToString());
```
```

The execution of the code fragment will result in the following output:

```
```
6 feet 9 inches plus 7 feet 8 inches is 14 feet 5 inches
```
```

Of course, you could define the operator*() function as a static member of the Length class, like this:

```
```cpp
static Length operator*(Length len1, Length len2)
{
   int inchTotal = len1.inches+len2.inches+inchesPerFoot*(len1.feet+len2.feet);
   return Length(inchTotal/inchesPerFoot, inchTotal%inchesPerFoot);
}
```
```

The parameters are the two Length objects to be added together to produce a new Length object. Because this is a static member of the class, the operator*() function is fully entitled to access the private members, feet and inches, of both the Length objects passed as arguments. Friend functions are not allowed in C++/CLI classes, and an external function would not have access to private members of the class, so you have no other possibilities for implementing the addition operator.

Because you are not working with areas resulting from the product of two Length objects, it really only makes sense to provide for multiplying a Length object by a numerical value. You can implement multiply operator overloading as a static member of the class, but let's define the function outside the class. The class would look like this:

```
```cpp
value class Length
{
private:
   int feet;
   int inches;

public:
   static initonly int inchesPerFoot = 12;

   // Constructor
   Length(int ft, int ins) : feet(ft), inches(ins) { }

   // A length as a string
```
```