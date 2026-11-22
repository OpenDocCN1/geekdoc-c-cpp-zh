# EXAMPLE

```
float f = 456.78;
cout << setiosflags(ios::scientific) << f << "\n";
```

displays the value of f in scientific notation.

Note that the manipulator setiosflags() equivalent to the member function setf() of ios class.

The manipulator resetiosflags() is used to clear the flags which were set by the setiosflags() manipulator earlier. The syntax of its usage is similar to that of the setiosflags() manipulator.

```
cout << resetiosflags(ios::scientific) << data;
```

iosflags is any flag defined in the class ios.

# EXAMPLE

```
float f = 34.567;
cout << resetiosflags(ios::scientific) << f << "\n";
```

reverts back to the fixed notation for floating point values.

Note that the manipulator resetiosflags() equivalent to the member function unsetf() of ios class.

# Program 17.4 To Illustrate Formatting Using Manipulators

```
#include <iostream.h>
#include <iomanip.h>

struct emp
{
 int empno;
 char name[20];
 float salary
};

int main(void)
{
 emp e[3] = {{121, "Nishu", 32300.67},
 {122, "Prashanth", 9450.98},
 {123, "Shyam", 145000.76)};

 cout << " List of Employees \n\n";
 cout << "Empno Name Salary << "\n\n";
 for(int i = 0; i < 3; i++)
 {
 cout << setw(10) << setiosflags(ios::left) << e[i].empno
 << setw(10) << setiosflags(ios::left) << e[i].name
 << setw(10) << setiosflags(ios::right)
 << setprecision(2) << setiosflags(ios::fixed)
 << e[i].salary << "\n";
 }

 return 0;
}
```