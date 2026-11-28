of structures are public by default, you do not need to use a function, as you do with class objects, to access them. You can access a member of any element by simply placing the dot operator and member name after the subscript. For example, the following expression refers to the title member of bookList[5]:

```
bookList[5].title
```

The following loop steps through the array, displaying the information stored in each element:

```
for (int index = 0; index < 20; index++)
{
    cout << bookList[index].title << endl;
    cout << bookList[index].author << endl;
    cout << bookList[index].publisher << endl;
    cout << bookList[index].price << endl << endl;
}
```

Because the members title, author, and publisher are string objects the individual characters making up the string can be accessed as well. The following statement displays the first character of the title member of bookList[10]:

```
cout << bookList[10].title[0];
```

And the following statement stores the character 't' in the fourth position of the publisher member of bookList[2]:

```
bookList[2].publisher[3] = 't';
```

Program 8-30 is a modification of Program 8-13 which calculates and displays payroll information for a set of employees. The original program used two parallel arrays to hold the hours and pay rates of the employees. This modified version uses a single array of structures.

# Program 8-30

```
// This program uses an array of structures to hold payroll data.
#include <iostream>
#include <iomanip>
using namespace std;

struct PayInfo
{
   int hours;        // Hours worked
   double payRate;   // Hourly pay rate
};

int main ()
{
   const int NUM_EMPS = 3;   // Number of employees
   int index;
   PayInfo workers[NUM_EMPS]; // Define an array of structures
   double grossPay;

   // Get payroll data
   cout << "Enter the hours worked and hourly pay rates of "
        << NUM_EMPS << " employees.";
```