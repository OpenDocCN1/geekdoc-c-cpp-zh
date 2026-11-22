
```cpp
#include<iostream>
using namespace std;
class Employee
{
    private:
        int idNum;
        double hourlyRate;
    public:
        Employee(int = 9999, double = 0.0);
        void setIdNum(const int);
        void setHourlyRate(const double);
        int getIdNum();
        double getHourlyRate();
};
Employee::Employee(int id, double rate)
{
    idNum = id;
    hourlyRate = rate;
}
void Employee::setIdNum(const int id)
{
    idNum = id;
}
void Employee::setHourlyRate(const double rate)
{
    hourlyRate = rate;
}
int Employee::getIdNum()
{
    return idNum;
}
double Employee::getHourlyRate()
{
    return hourlyRate;
}
int main()
{
    Employee one;
    Employee two(345);
    Employee three(678, 18.44);
    cout << "Employee one ID: " << one.getIdNum() <<
        " Rate: " << one.getHourlyRate() << endl;
    cout << "Employee two ID: " << two.getIdNum() <<
        " Rate: " << two.getHourlyRate() <<
        endl;
    cout << "Employee three ID: " << three.getIdNum() <<
        " Rate: " << three.getHourlyRate() <<
        endl;
    return 0;
}
```

Figure 8-8 Employee class with constructor that uses default arguments

![](img/931ae0131a3043a96531f0f62c6ccd8c_367_0.png)

Figure 8-9 Output of program in Figure 8-8

A constructor in the format shown in Figure 8-8, including parameters with default values, is a default constructor. The constructor in Figure 8-3, which takes no arguments, is also a default constructor. A constructor that requires no arguments is a default constructor, regardless of whether the constructor has an argument list and can accept arguments.

> Some C++ compilers allow you to provide argument default values in the function header instead of in the prototype. Most C++ programmers prefer providing constructor default values in the prototype. Using this style makes the programmers' intentions clear to anyone looking at the prototype.

## PITFALL: USING PARENTHESES WHEN INSTANTIATING AN OBJECT WITH A DEFAULT CONSTRUCTOR

In the main() function in Figure 8-8, the Employee that uses all the constructor default parameters is defined as follows:

```
Employee one;
```

This is the same format you would use if you had not written a constructor at all. Do not make the mistake of using the following to attempt to instantiate an Employee that uses no arguments:

```
Employee one();
```

The C++ compiler treats this statement as if you are prototyping a function named one() that takes no arguments and returns an Employee object. Although this is a legal function definition, and you might want to write such a function, it is not your intention if you are trying to define an Employee object named one. The correct way to define an Employee that uses all the default values of the constructor is Employee one;, with no parentheses.

### TWO TRUTHS AND A LIE: WRITING CONSTRUCTORS WITH PARAMETERS

- 1. A constructor's parameters can be provided with default values.
- 2. A constructor with default values for all its parameters is a default constructor.
- 3. The following declares a Student using a default constructor: Student s();

Student s(); ... This line really isn't what you think it is...

## OVERLOADING CONSTRUCTORS

Just like other C++ functions, constructors can be overloaded. Recall that overloading a function name allows you to use the same name for separate functions that have different parameter lists. Constructors for a given class must all have the same name as their class. Therefore, if you provide two or more constructors for the same class, they are overloaded by definition. As with other overloaded functions, two constructors used in the same class must have different parameter lists so that the compiler can tell them apart.

Suppose you create a Writer class, such as for applications used by a library or bookstore, and you want to be able to instantiate some Writer objects with first, middle, and last names, but be able to instantiate others with first and last names only. If you used the middle name as a third parameter in the constructor argument list, you could just provide a default value for it, and create some Writers with and some without the middle name. However, supplying the middle name as the last parameter in the list might not seem natural to you—it might seem more natural that the middle name is in the middle. So, instead of using one constructor with a default parameter, you can choose to create two constructors with different numbers of parameters so that your class client functions can use whichever version is more appropriate at the time.

Figure 8-10 shows a usable Writer class definition. Notice the two shaded constructors: one requires two parameters; the other requires three. The class also contains a toString() function that covers the contents of a Writer object to a single, usable string.

```
class Writer
{
    private:
        string firstName;
        string middleName;
        string lastName;
        // other data members can go here
    public:
        Writer( string, string, string);
        Writer( string, string );
        string toString();
        // other functions can go here
};
```

Figure 8-10 A Writer class definition containing overloaded constructors

> Java and C# programmers can use a built-in toString() method to convert objects to their string representations. C++ has no such built-in function, but C++ programmers can write one with the same identifier and purpose as in the example in Figure 8-10. Of course, the function could have been given a different identifier, such as getFullName().

In Figure 8-10, the Writer constructor that requires three parameters is implemented to use the parameters as the first, middle, and last name, in that order. The constructor that requires only two parameters uses them as the first and last name; the middle name is set to an empty string in the constructor body: Figure 8-11 shows a Writer class containing the implemented functions and a brief main() method that uses each constructor version. Figure 8-12 shows how the output correctly displays a Writer that is instantiated with three arguments as well as one that uses only two.

```
#include<iostream>
#include<string>
using namespace std;
class Writer
{
private:
string firstName;
string middleName;
string lastName;
// other data members go here
public:
Writer(string first, string middle, string last);
Writer(string first, string last);
string toString();
// other functions go here
};
Writer::Writer(string first, string middle, string last)
{
firstName = first;
middleName = middle;
lastName = last;
}
Writer::Writer(string first, string last)
{
firstName = first;
middleName = "";
lastName = last;
}
string Writer::toString()
{
string fullName;
if(middleName != "")
fullName = firstName + " " + middleName +
" " + lastName;
else
fullName = firstName + " " + lastName;
return fullName;
}
int main()
{
Writer oneWriter("Edgar", "Allen", "Poe");
Writer anotherWriter("Ernest", "Hemingway");
cout << oneWriter.toString() << endl;
cout << anotherWriter.toString() << endl;
return 0;
}
```

Figure 8-11 Program that uses the Writer class

![](img/931ae0131a3043a96531f0f62c6ccd8c_370_0.png)

Figure 8-12 Output of the program in Figure 8-11

> Although you might create several constructors for a class, most often you use only a single version of a constructor within an application. You usually create a class with several overloaded constructors so that those who use your class can choose how they instantiate objects, but your class's clients might choose to use just one constructor version.

Just as you can create ambiguous situations with functions, you can do the same with constructors if you are not careful. For example, if you create any two or more of the following constructors, you will create ambiguity when you try to instantiate an object using no arguments because the compiler cannot determine which constructor to use:

```
Employee();
Employee(int = 100);
Employee(int = 100, double = 0);
Employee(double = 5.15, int = 999);
```

> Just as ambiguous calls to ordinary functions are not allowed, ambiguous calls to constructors are ambiguous constructor calls.

### TWO TRUTHS AND A LIE: OVERLOADING CONSTRUCTORS

- 1. If you provide two or more constructors for the same class, they are overloaded by definition.
- 2. Two constructors used in the same class must have different names but identical parameter lists.
- 3. The following two constructor definitions might cause ambiguity:
   - Student(double = 4.0);
   - Student(string = "XXX");

The first two statements are true. The last statement is false because two constructors used in the same class must have different parameter lists, not different names.

## USING DESTRUCTORS

A destructor is a function that is called automatically each time an object is destroyed. An object is destroyed when it goes out of scope. For example, variables are destroyed at the end of the block in which they are declared. Just as a local variable always is destroyed by the end of the function in which it is declared. Just as with constructors, you have been using destructors in your programs whether you realized it or not. When you declare a simple scalar variable, such as int anumber, the variable anumber goes out of scope at the end of the block in which you declare it, and a destructor is called automatically. Similarly, when you declare an object such as Employee clerk, the clerk object ceases to exist at the end of
