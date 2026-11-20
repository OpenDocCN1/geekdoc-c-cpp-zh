object obj1 and we accessed all the four members of the class using the object obj1. When we run the above program then it generates errors because in the above program we accessed the private and protected members of the class inside in the main function of the program. A private member of a class is always local to the class and we cannot access a private member of a class outside from body of the class where it is declared and the protected member of a class is only accessible inside in the derived classes but we cannot access a protected member of a class outside from the class where we declared and outside from all the derived classes inside in any other function or inside in the main function of the program. The concept of the base and the derived classes is called inheritance. The inheritance will be covered in details later in this chapter.

# Program # 2

| Content |
| --- |
| Write a program that demonstrates the using of default and parameterized constructors. |
| #include <iostream>
#include <conio.h>
using namespace std;
class myclass
{
public:
myclass()
{
cout<<"Welcome to Object Oriented Programming in C++"<<"\n";
}
myclass(int x)
{
cout<<"The value of x = "<<x;
}
};
int main()
{
myclass Obj1; //Declare an object Obj1 from class myclass |