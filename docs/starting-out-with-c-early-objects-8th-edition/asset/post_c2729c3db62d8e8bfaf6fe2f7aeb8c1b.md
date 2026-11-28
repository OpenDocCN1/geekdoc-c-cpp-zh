
You can see why it's important to make sure that any time you assign values to array elements, the values are written within the array's boundaries.

### Watch for Off-By-One Errors

When working with arrays, a common type of mistake is the *off-by-one error*. This is an easy mistake to make because array subscripts start at 0 rather than 1. For example, look at the following code:

```
// This code has an off-by-one error
const int SIZE = 100;
int numbers[SIZE];
for (int count = 1; count <= SIZE; count++)
    numbers[count] = 0;
```

The intent of this code is to create an array of integers with 100 elements, and store the value 0 in each element. However, this code has an off-by-one error. The loop uses its counter variable, count, as a subscript with the numbers array. During the loop's execution, the variable count takes on the values 1 through 100, when it should take on the values 0 through 99. As a result, the first element, which is at subscript 0, is skipped. In addition, the loop attempts to use 100 as a subscript during the last iteration. Because 100 is an invalid subscript, the program will write data beyond the array's boundaries.

### Checkpoint

- 8.1 Define the following arrays:
  - A) empNum, a 100-element array of ints
  - B) payRate, a 25-element array of doubles
  - C) miles, a 14-element array of longs
  - D) stateCapital, a 50-element array of string objects.
  - E) lightYears, a 1,000-element array of doubles

- 8.2 What's wrong with the following array definitions?
  - int readings[-1];
  - double measurements[4.5];
  - int size;
  - string name[size];

- 8.3 What would the valid subscript values be in a four-element array of doubles?

- 8.4 What is the difference between an array's size declarator and a subscript?

- 8.5 What is “array bounds checking”? Does C++ perform it?

- 8.6 What is the output of the following code?
  ```
  int values[5], count;
  for (count = 0; count < 5; count++)
      values[count] = count + 1;
  
  for (count = 0; count < 5; count++)
      cout << values[count] << endl;
  ```

- 8.7 Complete the following program skeleton so it will have a 10-element array of int values called fish. When completed, the program should ask how many fish were caught by fishermen 1 through 10, and store this information in the array. Then it should display the data.

  ```
  #include <iostream>
  using namespace std;

  int main ()
  {
      const int NUM_MEN = 10;
      // Define an array named fish that can hold 10 int values.

      // You must finish this program so it works as
      // described above.
      return 0;
  }
  ```

## 8.4 Array Initialization

**CONCEPT:** Arrays may be initialized when they are defined.

Sometimes it is more appropriate to set variable values within a program than to input them. However, writing separate assignment statements for the individual elements of an array can mean a lot of typing, especially for large arrays. For example, consider Program 8-5.

```
// This program displays the number of days in each month.
#include <iostream>
#include <iomanip>
using namespace std;

int main()
{
    const int NUM_MONTHS = 12;
    int days[NUM_MONTHS];

    days[0] = 31; // January
    days[1] = 28; // February
    days[2] = 31; // March
    days[3] = 30; // April
    days[4] = 31; // May
    days[5] = 30; // June
    days[6] = 31; // July
    days[7] = 31; // August
    days[8] = 30; // September
    days[9] = 31; // October
    days[10] = 30; // November
    days[11] = 31; // December

    for (int month = 0; month < NUM_MONTHS; month++)
    {
        cout << "Month " << setw(2) << (month+1) << " has ";
        cout << days[month] << " days.\n";
    }
    return 0;
}
```

### Program Output

Month 1 has 31 days.
Month 2 has 28 days.
Month 3 has 31 days.
Month 4 has 30 days.
Month 5 has 31 days.
Month 6 has 30 days.
Month 7 has 31 days.
Month 8 has 31 days.
Month 9 has 30 days.
Month 10 has 31 days.
Month 11 has 30 days.
Month 12 has 31 days.

Fortunately, there is an alternative. As you saw briefly in Program 8-4, C++ allows you to initialize arrays when you define them. By using an initialization list, all the elements of the array can be easily initialized when the array is created. The following statement defines the days array and initializes it with the same values established by the set of assignment statements in Program 8-5:

```
int days[NUM_MONTHS] = {31, 28, 31, 30, 31, 30, 31, 31, 30, 31, 30, 31};
```

These values are stored in the array elements in the order they appear in the list. (The first value, 31, is stored in days[0], the second value, 28, is stored in days[1], and so forth). Figure 8-9 shows the contents of the array after the initialization.

### Figure 8-9

| Subscripts | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| | 31 | 28 | 31 | 30 | 31 | 30 | 31 | 31 | 30 | 31 | 30 | 31 |

Program 8-6 is a modification of Program 8-5. It initializes the days array at the time it is created rather than by using separate assignment statements. Notice that the initialization list is spread across multiple lines. The program also adds an array of string objects to hold the month names.

### Program 8-6

```
// This program displays the number of days in each month. It uses an
// array of string objects to hold the month names and an int array
// to hold the number of days in each month. Both are initialized with
// initialization lists at the time they are created.
#include <iostream>
#include <iomanip>
#include <string>
using namespace std;

int main()
{
   const int NUM_MONTHS = 12;
   string name[NUM_MONTHS] =
   { "January", "February", "March", "April",
      "May", "June", "July", "August",
      "September", "October", "November", "December" };

   int days[NUM_MONTHS] = {31, 28, 31, 30,
                           31, 30, 31, 31,
                           30, 31, 30, 31};

   for (int month = 0; month < NUM_MONTHS; month++)
   {
      cout << setw(9) << left << name[month] << " has ";
      cout << days[month] << " days.\n";
   }
   return 0;
}
```

### Program Output

January   has 31 days.
February  has 28 days.
March     has 31 days.
April     has 30 days.
May       has 31 days.
June      has 30 days.
July      has 31 days.
August    has 31 days.
September has 30 days.
October   has 31 days.
November  has 30 days.
December  has 31 days.

So far we have demonstrated how to fill an array with values and then display all the values. Sometimes, however, we want to retrieve one specific value from the array. Program 8-7 is a variation of Program 8-6 that displays how many days are in the month the user selects.

### Program 8-7

```
// This program allows the user to select a month and then
// displays how many days are in that month. It does this
// by "looking up" information it has stored in arrays.
#include <iostream>
#include <iomanip>
#include <string>
using namespace std;

int main()
{
   const int NUM_MONTHS = 12;
   int choice;
   string name[NUM_MONTHS] =
      { "January", "February", "March", "April",
        "May", "June", "July", "August",
        "September", "October", "November", "December" };

   int days[NUM_MONTHS] = {31, 28, 31, 30,
                           31, 30, 31, 31,
                           30, 31, 30, 31};

   cout << "This program will tell you how many days are "
        << "in any month.\n\n";

   // Display the months
   for (int month = 1; month <= NUM_MONTHS; month++)
      cout << setw(2) << month << "  " << name[month-1] << endl;

   cout << "\nEnter the number of the month you want: ";
   cin >> choice;

   // Use the choice the user entered to get the name of
   // the month and its number of days from the arrays.
   cout << "The month of " << name[choice-1] << " has "
        << days[choice-1] << " days.\n";

   return 0;
}
```

### Program Output with Example Input Shown in Bold

This program will tell you how many days are in any month.

1 January
2 February
3 March
4 April
5 May
6 June
7 July
8 August
9 September
10 October
11 November
12 December

Enter the number of the month you want: 4[Enter]
The month of April has 30 days.
