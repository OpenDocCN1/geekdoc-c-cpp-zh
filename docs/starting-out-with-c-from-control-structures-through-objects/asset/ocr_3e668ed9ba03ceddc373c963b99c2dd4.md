# Program 15-7 (continued)

```
// Display the grade data.
cout << fixed << setprecision(2);
cout << "The raw score is "
     << exam.getRawScore() << endl;
cout << "The curved score is "
     << exam.getScore() << endl;
cout << "The curved grade is "
     << exam.getLetterGrade() << endl;

return 0;
}
```

# Program Output with Example Input Shown in Bold

Enter the student's raw numeric score: **87 [Enter]**
Enter the curve percentage for this student: **1.06 [Enter]**
The raw score is 87.00
The curved score is 92.22
The curved grade is A

It is important to note that even though a derived class may redefine a function in the base class, objects that are defined of the base class type still call the base class version of the function. This is demonstrated in Program 15-8.

# Program 15-8

```
// This program demonstrates that when a derived class function
// overrides a base class function, objects of the base class
// still call the base class version of the function.
#include <iostream>
using namespace std;

class BaseClass
{
   public:
      void showMessage()
         { cout << "This is the Base class.\n"; }
};

class DerivedClass : public BaseClass
{
   public:
      void showMessage()
         { cout << "This is the Derived class.\n"; }
};

int main()
{
   BaseClass b;
   DerivedClass d;
```