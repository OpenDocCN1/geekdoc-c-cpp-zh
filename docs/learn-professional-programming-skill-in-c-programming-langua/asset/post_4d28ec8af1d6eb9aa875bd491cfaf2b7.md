
from rest of the program and we cannot access any member of a class without the using of an object of that class.

## The Declaration of Objects

When we declare a class then it becomes a user-defined data type and allows us to declare objects. An object can be declared from a class by using the name of a class followed by an object name or list of objects separated by commas. Following is a general declaration that declares objects from a class:

```
Class_Name <Object-1, Object-2, Object-3 ......... , Object-n;>
```

The Class_Name indicates the name of a class from which we want to declare objects and the list from Object-1 to Object-n indicates the number of objects we want to declare from a class. When we declare an object from a class then we give a user-defined name to that object. The user-defined name of an object must be a valid identifier that must follows the C++ programming language variables naming convention. When we want to declare more objects from a class at the same time then we write all the objects names in a list and put commas between them. When we declare an object from a class then a memory location is created for that object in the computer memory. The memory location of an object represents the complete structure of a class and each member data of a class has its own memory location in that memory location of an object. Therefore, we can say that when a memory location is created for an object then that memory location of an object further divided into small memory locations according to the member data of a class from which we declare that object.

## Accessing the Class Members using Objects

An object is a variable that is declared from a class and it is used to access the members of that class from which we declared this object. A class has usually three types of members such as private, protected, and public. The public members of a class can be accessed anywhere in a program while the private and protected members of a class cannot be accessed anywhere in the program like public members. The private member of a class only can be accessed inside in a class where it is declared and the protected member of a class can be accessed only inside in a class where we declared and inside in all the derived classes we derived from that class but a protected member cannot be accessed outside from the class where we declared that protected member and outside from its all derived classes. We can access the public members of a class anywhere in the entire program directly using an object of that class and the protected and private members cannot be accessed outside from their scopes directly using an object of the class. Following is the general declaration to access the members of a class using object of that class:

```
Object_Name . Member_Data
Object_Name . Member_Function
```

To access the class members, a dot operator (.) is used between the object name and the class member we want to access. In the above declaration the Object_Name indicates the name of an object we want to use it and access the class members, the Member_Data indicates the member data of a class we want to access, and the Member_Function indicates the name of a member function of a class we want to access.

## Program # 1

| Content |
| :--- |
| Write a program that demonstrates the access of private, protected, and public members of a class using an object of the class. |
| #include <conio.h> |
| #include <iostream> |
| using namespace std; |
| |
| class myclass |
| { |
| private: |
| int x;    //Declare an integer variable x as a private |
| protected: |
| int y;             //Declare an integer variable y as a protected |
| public: |
| double z;          //Declare a double variable z as a public |
| public: |
| void myfunc(void)  //Declare a member function as a public |
| { |
| cout<<"Welcome to Object Oriented Programming in C++"; |
| } |
| }; |
| |
| int main() |
| { |
| myclass Obj1;      //Declare an object Obj1 from the class |
|                   //myclass |
| Obj1.x = 2;        //Access the private member data x |
| Obj1.y = 3;        //Access the protected member data y |
| Obj1.z = 5;        //Access the public member data z |
| Obj1.myfunc();     //Access the public member function |
|                   //myfunc() |
| getch(); |
| return 0; |
| } |

In the above program we declared a class myclass. The myclass is a user-defined name of the class we declared. The class myclass contains four members, three members are member data, and one member is a member function. The member data of the above class are three ordinary variables such as variable x, y, and z. The variables x and y are integer variables and variable z is a double variable. The access level of the variable x is private, the access level of the variable y is protected, and the access level of the variable z is public. The access level of the member function myfunc() is also public. In the main function of the above program we declared an object Obj1 and we accessed all the four members of the class using the object Obj1. When we run the above program then it generates errors because in the above program we accessed the private and protected members of the class inside in the main function of the program. A private member of a class is always local to the class and we cannot access a private member of a class outside from body of the class where it is declared and the protected member of a class is only accessible inside in the derived classes but we cannot access a protected member of a class outside from the class where we declared and outside from all the derived classes inside in any other function or inside in the main function of the program. The concept of the base and the derived classes is called inheritance. The inheritance will be covered in details later in this chapter.

## Program # 2

| Content |
| --- |
| Write a program that demonstrates the using of default and parameterized constructors. |
| #include <iostream> |
| #include <conio.h> |
| using namespace std; |
| class myclass |
| { |
| public: |
| myclass() |
| { |
| cout<<"Welcome to Object Oriented Programming in C++"<<"\n"; |
| } |
| myclass(int x) |
| { |
| cout<<"The value of x = "<<x; |
| } |
| }; |
| int main() |
| { |
| myclass Obj1; //Declare an object Obj1 from class myclass |
| myclass Obj2(3); //Declare an object Obj2 with one argument |
| getch(); |
| return 0; |
| } |

In the above program we declared a class myclass. The myclass is a user-defined name of a class we declared. In the above class we declared two constructors, the first constructor is a default or parameter-less constructor and the second constructor is a parameterized constructor that takes one argument as an integer variable. In the main function of the above program we declared two objects Obj1 and Obj2. The object Obj1 is a parameter-less object that does not take any argument or parameter and the second object Obj2 takes one argument. When we run the above program then the first object Obj1 calls or invokes the default or parameter-less constructor and displays a text message on the screen while the second object Obj2 calls the parameterized constructor and displays the value of the variable x i.e. 3 we passed as an argument to the object Obj2.

## Program # 3

| Content |
| :--- |
| Write a program that reads two integer values from the keyboard and displays them on the screen using a constructor. |
| #include <conio.h> |
| #include <iostream> |
| using namespace std; |
| class A |
| { |
| private: |
| int x, y; |
| public: |
| A() //Declare a default constructor |
| { |
| cout<<"Enter two integer values"<<"\n"; |
| cin>>x>>y; |
| cout<<"The value of x = "<<x<<"\n"; |
| cout<<"The value of y = "<<y; |
| } |
| }; |
| |
| int main() |
| { |
| A Obj1; //Declare an object Obj1 that invokes a constructor A |
| getch(); |
| return 0; |
| } |

In the above program we declared two private integer variables x, and y and one constructor A() and in the main function of the program we declared an object Obj1 of the class A. When we run the above program then the object Obj1 automatically invokes the constructor A() that reads two integer values from the keyboard and stores them in variables x and y and then displays them on the screen.

## Program # 4

```
Write a program that reads two integer values from the keyboard
using a member function of the class and displays these values
on the screen using another member function of the class.
#include <conio.h>
#include <iostream>
using namespace std;
class A
{
private:
int x, y;
public:
void input()
{
cout<<"Enter two integer values"<<"\n";
cin>>x>>y;
}
```
