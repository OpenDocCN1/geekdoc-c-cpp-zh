```
Input-Output:
Enter i, f and c of t
1
2
r
The values of t =
1
2
r
```

# Explanation

In Program 13.28, the class temp is defined with three private member data i, f and e of type int, float and char respectively. The class also has the member functions get( ) and display( ) to accept and display the member data of the objects of the class.

In the main( ), it is declared to be an object of class temp type. The variable p is declared to be a pointer to the member function get( ) of the class temp and is assigned the address of the member function to the declarative statement void (temp::*p)() = &temp::get. The variable q is declared to be a pointer to the member function display( ) of the class temp and is assigned the address of the member function with the declarative statement void (temp::*q)() = &temp::display. The member data of the object t are accepted with the statement (t.*p)( ); and they are displayed with the statement (t.*q)( );

# 13.22 Accessing Private Member Data Directly through Pointers

We know that private member data of a class are accessible only within its member functions and thereby they are protected from other functions. However, using pointers to objects, we can defeat it (which is not advocated). We can manipulate the member data of an object indirectly through its pointer. Programs 13.29–13.331 illustrate this.

# Program 13.29 Accessing Private Member Data Directly through Pointers, When the Class has Even Public Member Data Also

```
#include <iostream.h>
#include <conio.h>
class temp
{
private:
int i;
public:
int j;
temp()
{
i = 10;
}
};
```