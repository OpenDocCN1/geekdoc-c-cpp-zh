
8.33 Complete the following program so it defines an array of 10 Yard objects. The program should use a loop to ask the user for the length and width of each yard. Then it should use a second loop to display the length and width of each yard. To do this you will need to add two member functions to the Yard class.

```
#include <iostream>
using namespace std;

class Yard
{
private:
   int length, width;
public:
   Yard()
   { length = 0; width = 0; }
   void setLength(int l)
   { length = l; }
   void setWidth(int w)
   { width = w; }
};

int main ()
{
   // Finish this program.
}
```

## Arrays of Structures

As mentioned earlier in this section, array elements can also be structures. This is useful when you want to store a collection of records that hold multiple data fields, but you aren’t using objects. Program 8-13, which we saw earlier in this chapter, showed how related information of different data types can be stored in parallel arrays. These are two or more arrays with a relationship established between them through their subscripts. Because structures can hold multiple items of varying data types, a single array of structures can be used in place of several arrays of regular variables.

An array of structures is defined like any other array. Assume the following structure declaration exists in a program:

```
struct BookInfo
{
   string title;
   string author;
   string publisher;
   double price;
};
```

The following statement defines an array, bookList, which has 20 elements. Each element is a BookInfo structure.

```
BookInfo bookList[20];
```

Each element of the array may be accessed through a subscript. For example, bookList[0] is the first structure in the array, bookList[1] is the second, and so forth. Because members of structures are public by default, you do not need to use a function, as you do with class objects, to access them. You can access a member of any element by simply placing the dot operator and member name after the subscript. For example, the following expression refers to the title member of bookList[5]:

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

## Program 8-30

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

## Program 8-30 (continued)

```
for (index = 0; index < NUM_EMPS; index++)
{
   cout << "\nHours worked by employee #" << (index + 1);
   cout << ": ";
   cin >> workers[index].hours;
   cout << "Hourly pay rate for employee #";
   cout << (index + 1) << ": ";
   cin >> workers[index].payRate;
}
// Display each employee's gross pay
cout << "\nHere is the gross pay for each employee:\n";
cout << fixed << showpoint << setprecision(2);
for (index = 0; index < NUM_EMPS; index++)
{
   grossPay = workers[index].hours * workers[index].payRate;
   cout << "Employee #" << (index + 1);
   cout << ": $ " << setw(7) << grossPay << endl;
}
return 0;
}
```

## Program Output with Example Input Shown in Bold

```
Enter the hours worked and hourly pay rates of 3 employees.
Hours worked by employee #1: 10[Enter]
Hourly pay rate for employee #1: 9.75[Enter]

Hours worked by employee #2: 20[Enter]
Hourly pay rate for employee #2: 10.00[Enter]

Hours worked by employee #3: 40[Enter]
Hourly pay rate for employee #3: 20.00[Enter]

Here is the gross pay for each employee:
Employee #1: $ 97.50
Employee #2: $ 200.00
Employee #3: $ 800.00
```

You can initialize an array of structures the same way you initialize an array of class objects, with a constructor. Here is the structure declaration from Program 8-30 modified to include a constructor. It accepts two arguments, but also has default values in case a structure variable is created without passing any values to the constructor.

```
struct PayInfo
{
   int hours;        // Hours worked
   double payRate;   // Hourly pay rate

   PayInfo(int h = 0, double p = 0.0) // Constructor
   {
      hours = h;
      payRate = p;
   }
};
```

Using this structure declaration, the array in Program 8-30 could now be initialized as follows:

```
PayInfo workers[NUM_EMPS] = { PayInfo(10, 9.75),
   PayInfo(20, 10.00),
   PayInfo(40, 20.00) };
```

Notice that the syntax for initializing members in an array of structures is the same as for initializing members in an array of objects. It is different from the syntax presented in Chapter 7 for initializing a single structure.

## Checkpoint

For questions 8.34–8.38, assume the Product structure is declared as follows:

```
struct Product
{
   string description; // Product description
   int partNum; // Part number
   double cost; // Product cost
};
```

- 8.34 Add two constructors to the Product structure declaration. The first should be a default constructor that sets the description member to the null string and the partNum and cost members to zero. The second constructor should have three parameters: a string, an int, and a double. It should copy the values of the arguments into the description, partNum, and cost members.

- 8.35 Write a definition for an array named items that can hold 100 Product structures.

- 8.36 Write statements that store the following information in the first element of the items array you defined in question 8.35.
Description: Claw Hammer
Part Number: 547
Part Cost: $8.29

- 8.37 Write a loop that displays the contents of the entire items array you created in question 8.35.

- 8.38 Write the definition for an array of five Product structures, initializing the first three elements with the following information:

| Description | Part Number | Cost |
|---|---|---|
| Screwdriver | 621 | $ 1.72 |
| Socket set | 892 | 18.97 |
| Claw hammer | 547 | 8.29 |

- 8.39 Write a structure declaration called Measurement, with the following members:
miles, an int
hours, a double

- 8.40 Write a structure declaration called Destination, with the following members:
city, a string object
travelTime, a Measurement structure (declared in Checkpoint 8.39)

- 8.41 Define an array of 20 destination structures (see Checkpoint 8.40). Write statements that store the following information in the fifth array element:
City: Tupelo
Miles: 375
Hours: 7.5

## 8.13 National Commerce Bank Case Study

The National Commerce Bank has hired you as a contract programmer. Your first assignment is to write a function that will be used by the bank's automated teller machines (ATMs) to validate a customer's personal identification number (PIN).

Your function will be incorporated into a larger program that asks the customer to input his or her PIN on the ATM's numeric keypad. (PINs are four-digit numbers. The program stores each digit in an element of an int array.) The program also retrieves a copy of the customer's actual PIN from a database. (The PINs are also stored in the database as four element arrays.) If these two numbers match, then the customer's identity is validated. Your function should compare the two arrays and determine whether they contain the same numbers.

Here are the specifications your function must meet.

**Parameters** The function should accept three arguments. The first is an array holding the digits entered by the customer. The second is an array holding the digits of the customer's correct PIN, retrieved from a bank's database. The final argument indicates the number of digits in a PIN. This is set in the program to 4. However, by passing this argument to the function it makes the program easier to update in the future if the bank decides to change the PIN size.

**Return value** The function should return a Boolean true value if the two arrays are identical. Otherwise, it should return false.

Here is the pseudocode for the function:

```
For each element in the first array
    Compare the element with the corresponding one in the 2nd array
    If the two elements contain different values
        Return false
    End If
End For // if we made it this far the values are the same
Return true
```

You have only been asked to write a function that performs the comparison between the customer's input and the PIN that was retrieved from the database, however, code must also be written to test it. Program 8-31 is a complete program that includes both the function and a test driver.
