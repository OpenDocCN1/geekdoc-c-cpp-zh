
![](img/931ae0131a3043a96531f0f62c6ccd8c_330_0.png)

Figure 7-20 Output of application in Figure 7-19

So, in summary, in C++ a class's members can be organized in a large number of ways:

- A class can contain any number of non-static fields, static fields, non-static functions and static functions, and any of them might be public or not.
- A non-class function (like a main() function) can never directly access a class's private fields or functions whether they are static or not.
- If you use an object in a non-class function (like a main() function), it can access a class's public fields and functions, whether they are static or non-static.
- If you do not use an object in a non-class function, then you can use the class name to access a class's public static fields and functions, but not its instance fields and functions.
- If you want to use a class's function to access a static field, then the function must be static.
- A non-static function can use a static field, but a static function cannot use a non-static field.

### TWO TRUTHS AND A LIE: USING STATIC CLASS MEMBERS
1. If a class has a non-static field, and you instantiate 10 objects, 10 separate fields are stored in memory.
2. If a class has a static field, and you instantiate 10 objects, only one copy of the field resides in memory.
3. In C++, you must use a static function without an object.

This statement is false in C++. You can use a static function with or without an object.

## UNDERSTANDING THE THIS POINTER

When you define a class, you include fields and functions. If the class has two non-static fields and one static field such as the Employee class shown in Figure 7-21, and you then declare two Employee objects (see shading in main() function), you reserve storage for two versions of the non-static fields. However, you store only one version of the static field that every object can use. Figure 7-22 shows how the data fields are stored for the two objects declared in the main() function in Figure 7-21. The clerk and the driver each have their own ID number and payRate, but only one companyIDnum is stored in memory. In the main() function, each object is created and passed to a display() function that accepts an Employee parameter. Figure 7-23 shows the program output.

```cpp
#include <iostream>
using namespace std;
class Employee
{
    private:
        int idNum;
        double payRate;
        const static int COMPANY_ID_NUM;
    public:
        void setIdNum(int);
        void setPayRate(double);
        int getIdNum();
        double getPayRate();
        static int getCompanyIdNum();
};
const int Employee::COMPANY_ID_NUM = 12345;
void Employee::setIdNum(int id)
{
    idNum = id;
}
void Employee::setPayRate(double rate)
{
    payRate = rate;
}
int Employee::getIdNum()
{
    return idNum;
}
double Employee::getPayRate()
{
    return payRate;
}
int Employee::getCompanyIdNum()
{
    return COMPANY_ID_NUM;
}
int main()
{
    Employee clerk, driver;
    void display(Employee);
    clerk.setIdNum(777);
    clerk.setPayRate(13.45);
    driver.setIdNum(849);
    driver.setPayRate(16.79);
    display(clerk);
    display(driver);
    return 0;
}
```

In Figure 7-21, each Employee object is passed by value to the display() function by the local identifier emp within the function.

```cpp
void display(Employee emp)
{
    cout << "Employee #" << emp.getIdNum() <<
         "\n's pay rate is " << emp.getPayRate() <<
         "\nThe company ID is #" << emp.getCompanyIdNum() <<
         endl;
}
```

Figure 7-21 (continued)

![](img/931ae0131a3043a96531f0f62c6ccd8c_332_0.png)

Figure 7-22 How non-static and static fields are stored in the program in Figure 7-21

![](img/931ae0131a3043a96531f0f62c6ccd8c_332_1.png)

Figure 7-23 Output of program in Figure 7-21

Each Employee needs a unique ID number, so that field is not made static. Because all Employee objects use the same company ID, it would be wasteful to store multiple copies of the same value. Additionally, if the static value required changing (if, for example, the company acquired a new company ID number), then if there was a separate field for each Employee, each version associated with each object would have to be updated. As a static field, COMPANY_ID_NUM is stored once.

Just as it would be wasteful to store a shared company ID number separately for each declared Employee, it also would waste space if you stored the code for the member functions setIdNum(), getIdNum(), setPayRate(), and getPayRate() separately for each Employee. The Employee class in Figure 7-21 contains only a few member functions. Imagine an Employee class with 20 member functions, and a program that declares 1,000 Employee objects. If the same function code were stored repeatedly for every instance of a class, the storage requirements would be enormous.

Luckily, C++ does not store member functions separately for each instance of a class. Instead, one copy of each member function is stored, and each instance of a class uses the same function code. Whether you use the expression clerk.getIDNum() or driver.getIDNum(), you call the same copy of the getIDNum() function. This does not mean the output results are identical, as you can see from Figure 7-23. Even though each call to the function uses the same programming instructions, each call to getIDNum() uses a different memory location to access the appropriate idNum.

Because only one copy of each function exists, when you call a non-static member function, it needs to know which object to use. To ensure that the function uses the correct object, you use the object's name, such as clerk or driver, with the dot operator. The address of the correct object, clerk or driver, is then automatically passed to the non-static function.

Within a function like getIDNum(), the address of the calling object is stored in a special pointer called the this pointer. The this pointer holds the memory address of the current object that is using the function; that's why it is named this—it refers to “this object” as opposed to any other object. The this pointer is automatically supplied every time you call a non-static member function of a class. For example, when you make the function call clerk.getIDNum(), the actual function call made by the compiler is getIDNum(&clerk). Similarly, when you make the function call driver.getIDNum(), the actual function call is getIDNum(&driver). In other words, when you use an object, the dot operator, and a non-static function of the object's class, you actually pass the specific object's address to the function as an unseen argument. The actual argument list used by the compiler for the getIDNum() function is getIDNum(Employee *this). The getIDNum() function receives a pointer to an Employee object; the automatically supplied object address is the means by which the function knows which Employee's data to retrieve.

> Don't explicitly send the address of the object when you call a non-static member function; if you do, the function receives two address values—the one you typed and the one automatically sent.

> The this pointer also is passed to non-static member functions when they receive additional, explicitly stated arguments. For example, Figure 7-24 shows a class that contains a setData() member function. In addition, it receives a pointer to the object it manipulates. When you make the statement receptionist.setData(345); the actual parameter list used by the compiler for setData() is setData(Employee *this, const int id). The actual function call made by the compiler is setData(&receptionist, 345). When you call a non-static member function of an object, the first argument sent to the function is a pointer that holds the address of the object to which you are referring.

> The this pointer is a constant pointer. You cannot modify it, as in the following:
> this = &someOtherObject; // illegal!

## USING THE this POINTER EXPLICITLY

Within any member function, you can prove that the this pointer exists and that it holds the address of the current object. You do so by explicitly using the this pointer to access the object's data fields. In Figure 7-24, the four non-static Employee class member functions have been rewritten to explicitly refer to the this pointer when an object's field is used. Notice in the shaded sections of the figure that the this pointer can precede any field. If you substitute the functions in Figure 7-24 for their counterparts in the original class definition in Figure 7-21, there is no difference in the execution of the program; there would be no difference in any program that uses the Employee class. The versions of the functions shown in Figure 7-24 simply illustrate that the this pointer exists, and that you can refer to the contents stored in the this pointer like you can with any other pointer—by placing an asterisk in front of the pointer's name. (The parentheses are required in (*this).employeeIdNum because only this is a pointer. Without the parentheses, the compiler would treat this.employeeIdNum as a pointer, which it is not—it is an integer, and you cannot dereference it using the asterisk.)

```cpp
void Employee::setIdNum(int id)
{
   (*this).idNum = id;
}
void Employee::setPayRate(double rate)
{
   (*this).payRate = rate;
}
int Employee::getIdNum()
{
   return (*this).idNum;
}
double Employee::getPayRate()
{
   return (*this).payRate;
}
```

Figure 7-24 Employee non-static member functions explicitly using the this pointer

## USING THE POINTER-TO-MEMBER OPERATOR

Figure 7-25 shows yet another way to use the this pointer. The functions operate like those in Figure 7-24, but they use the C++ pointer-to-member operator, which looks like an arrow and is constructed by using a dash followed by a right-angle bracket (or greater-than sign). Any pointer variable that is declared to point to an object can be used to access individual fields or functions of that class by using the parentheses and the asterisk shown in Figure 7-24. Or, the pointer-to-member operator shown in Figure 7-25 can be used.
