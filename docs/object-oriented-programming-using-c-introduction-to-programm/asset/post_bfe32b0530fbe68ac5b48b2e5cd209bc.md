
## CLASS FEATURES AND DESIGN ISSUES

In this chapter, you will:

- Classify the roles of member functions
- Understand constructors
- Write constructors both with and without parameters
- Overload constructors
- Create destructors
- Understand composition
- Learn how, why, and when to use the preprocessor directives #ifndef, #define, and #endif
- Master techniques for improving classes

The ability to create classes provides a major advantage to object-oriented programming. Classes let you encapsulate data and functions, and therefore allow you to think of programming objects as you do their real-world counterparts. You have started to learn about classes; this chapter provides information about useful class features and capabilities, and offers advice on creating easy-to-use and reusable classes.

## CLASSIFYING THE ROLES OF MEMBER FUNCTIONS

You can create an infinite number of classes and write an infinite number of functions within those classes. You use the data members of a class to describe the state of an object, and you use the member functions to work with those data members. So far, you have learned about functions that assign values to data and then display those values. Eventually, you want to add many other specialized functions to your classes. The roles of member functions can be classified into four basic groups:

- Inspector functions, also called access functions. These functions return information about an object's state, or display some or all of an object's attributes. An inspector function typically has a name such as getName() or displayValues(). A subcategory of access functions is predicate functions. These functions test the truth of some condition, such as isdigit() (which determines if a character is a digit) and isupper() (which determines if a character is uppercase).

- Mutator functions, also known as implementors. These functions change an object's state or attributes. A mutator function often has a name such as setData(), which obtains values from an input device and assigns those values to an object's data members, or a name such as computeValue(), which calculates a data member based on values in other data members.

- Auxiliary functions, also known as facilitators. These functions perform some action or service, such as sorting data or searching for data. A typical name for an auxiliary function is sortAscending() or findLowestValue().

- Manager functions. These functions create and destroy objects for you. They perform initialization and cleanup. Called constructors and destructors, these functions have special properties that you need to understand to have full command of class capabilities.

In Chapter 7 you created classes containing inspector functions that retrieved private data from within a class object and mutator functions that set the values for the private data. You also wrote some auxiliary functions that performed a service for a class, such as verifying a date. In this chapter, you will concentrate on manager functions—those that are used to create and destroy objects.

### TWO TRUTHS AND A LIE: CLASSIFYING THE ROLES OF MEMBER FUNCTIONS

- Inspector functions, also called access functions, return information about an object's state, or display some or all of an object's attributes.
- Constructors, also known as implementors, change an object's state or attributes.
- Manager functions create and destroy objects for you.

## UNDERSTANDING CONSTRUCTORS

A **constructor** is a function that is called automatically each time an object is created. You have been using constructors all along in your programs, even if you haven't realized it. When you declare a simple scalar variable, such as `int someNumber`, C++ calls an internal constructor that reserves a memory location of the correct size for an integer, and attaches the name `someNumber` to that location. The value at the `someNumber` location might be anything; in other words, C++ does not automatically initialize the variable, and its contents are garbage.

The definition `int someNumber = 23;` calls a different constructor that reserves memory for an `int`, attaches an identifier to it, and assigns a value. This definition sends the constant value 23 to the constructor. This definition does not look like it contains a function call, the following one does:

```
int someNumber(23);
```

This definition does exactly the same things as the one that uses the assignment operator—it allocates memory, attaches the name `someNumber`, and assigns a value. You can use these two definition statements interchangeably.

In the same way, if you have defined a class named `Employee`, then `Employee clerk;` reserves memory and assigns a name, but does not initialize the values of any data members of `clerk`. If the `clerk` object contains an ID number and a pay rate, both fields will hold garbage. If the statement `Employee clerk;` compiles successfully, you know that either the programmer has written no constructor for the `Employee` class, or that the programmer has written a default constructor. A **default constructor** is one that does not require any arguments.

With some `Employee` classes you define, you also may be able to make the following statement:

```
Employee clerk(23);
```

If this statement compiles without error, it means the Employee class contains a constructor that accepts an integer argument; in other words, the Employee class contains a **non-default constructor**. The statement Employee clerk(23); reserves enough memory for an Employee—the precise amount of memory depends on the size of an Employee object. It then attaches a name to that memory location (clerk), and passes a value (23), to the clerk Employee. Possibly, the 23 is used as an Employee ID number, pay rate, or age. You can’t tell what the 23 is used for by looking at the statement Employee clerk(23);. However, assuming the statement compiles, you do know that an Employee can be constructed with an initial value in the same way that an integer can.

Because an integer is a scalar variable, someNumber occupies one memory location and only that location can assume the assigned value. When you write int someNumber(23);, you know where the integer constructor is assigning the 23—to the someNumber variable. In contrast, because Employee is a class, it may have many data members. When you write Employee clerk(23);, you don’t know which data member, if any, will receive the 23 unless you can look at the code within the body of the constructor.

![](img/931ae0131a3043a96531f0f62c6ccd8c_359_0.png)

## WRITING CONSTRUCTORS WITHOUT PARAMETERS

Until now, when you created class objects, you let C++ provide its own default constructor for the objects. For example, Figure 8-1 shows an Employee class similar to other classes you have seen. The class contains two data fields and two public functions. In the main() function, an Employee object is created using the automatically supplied default constructor. When its contents are displayed just after creation, the object’s fields hold garbage, as shown in the first two lines of output in Figure 8-2. After reasonable values are assigned to the Employee object using the class’s setIdNum() and setHourlyRate() functions, the object holds valid values, as shown in the last two output lines in the same figure.

```
#include<iostream>
using namespace std;
class Employee
{
    private:
        int idNum;
        double hourlyRate;
    public:
        void setIdNum(const int);
        void setHourlyRate(const double);
        int getIdNum();
        double getHourlyRate();
};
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
    Employee assistant;
    cout << "Before setting values" << endl;
    cout << " ID: " << assistant.getIdNum() <<
        " Rate: " << assistant.getHourlyRate() <<
        endl;
    assistant.setIdNum(4321);
    assistant.setHourlyRate(12.75);
    cout << "After setting values" << endl;
    cout << " ID: " << assistant.getIdNum() <<
        " Rate: " << assistant.getHourlyRate() <<
        endl;
    return 0;
}
```

Figure 8-1 Employee class that uses automatically supplied constructor
