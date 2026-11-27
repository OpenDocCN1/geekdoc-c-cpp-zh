
Compiling this statement will produce an error message such as “Cannot convert int to Day.” When assigning a value to an enum variable, you should use a valid enumerator. However, if circumstances require that you store an integer value in an enum variable, you can do so by casting the integer. Here is an example:

```cpp
workDay = static_cast<Day>(3);
```

This statement will produce the same results as:

```cpp
workDay = THURSDAY;
```

## Assigning an Enumerator to an int Variable

Although you cannot directly assign an integer value to an enum variable, you can directly assign an enumerator to an integer variable. For example, the following code will work just fine.

```cpp
enum Day { MONDAY, TUESDAY, WEDNESDAY, THURSDAY, FRIDAY };
int x;
x = THURSDAY;
cout << x << endl;
```

When this code runs it will display 3. You can also assign a variable of an enumerated type to an integer variable, as shown here:

```cpp
Day workDay = FRIDAY;
int x = workDay;
cout << x << endl;
```

When this code runs it will display 4.

## Comparing Enumerator Values

Enumerator values can be compared using the relational operators. For example, using the Day data type we have been discussing, the following expression is true.

```cpp
FRIDAY > MONDAY
```

The expression is true because the enumerator FRIDAY is stored in memory as 4 and the enumerator MONDAY is stored as 0. The following code will display the message “Friday is greater than Monday.”

```cpp
if (FRIDAY > MONDAY)
    cout << "Friday is greater than Monday.\n";
```

You can also compare enumerator values with integer values. For example, the following code will display the message “Monday is equal to zero.”

```cpp
if (MONDAY == 0)
    cout << "Monday is equal to zero.\n";
```

Let’s look at a complete program that uses much of what we have learned so far. Program 11-11 uses the Day data type that we have been discussing.

## Program 11-11

```cpp
// This program demonstrates an enumerated data type.
#include <iostream>
#include <iomanip>
using namespace std;
enum Day { MONDAY, TUESDAY, WEDNESDAY, THURSDAY, FRIDAY };
int main()
{
   const int NUM_DAYS = 5; // The number of days
   double sales[NUM_DAYS]; // To hold sales for each day
   double total = 0.0; // Accumulator
   int index; // Loop counter
   // Get the sales for each day.
   for (index = MONDAY; index <= FRIDAY; index++)
   {
      cout << "Enter the sales for day "
           << index << ": ";
      cin >> sales[index];
   }
   // Calculate the total sales.
   for (index = MONDAY; index <= FRIDAY; index++)
      total += sales[index];
   // Display the total.
   cout << "The total sales are $" << setprecision(2)
        << fixed << total << endl;
   return 0;
}
```

## Program Output with Example Input Shown in Bold

Enter the sales for day 0: **1525.00** [Enter]
Enter the sales for day 1: **1896.50** [Enter]
Enter the sales for day 2: **1975.63** [Enter]
Enter the sales for day 3: **1678.33** [Enter]
Enter the sales for day 4: **1498.52** [Enter]
The total sales are $8573.98

## Anonymous Enumerated Types

Notice that Program 11-11 does not define a variable of the Day data type. Instead it uses the Day data type's enumerators in the for loops. The counter variable index is initialized to MONDAY (which is 0), and the loop iterates as long as index is less than or equal to FRIDAY (which is 4). When you do not need to define variables of an enumerated type, you can actually make the type anonymous. An anonymous enumerated type is simply one that does not have a name. For example, in Program 11-11 we could have declared the enumerated type as:

```cpp
enum { MONDAY, TUESDAY, WEDNESDAY, THURSDAY, FRIDAY };
```

This declaration still creates the enumerators. We just can't use the data type to define variables because the type does not have a name.

## Using Math Operators to Change the Value of an enum Variable

Even though enumerators are really integers, and enum variables really hold integer values, you can run into problems when trying to perform math operations with them. For example, look at the following code.

```cpp
Day day1, day2; // Defines two Day variables.
day1 = TUESDAY; // Assign TUESDAY to day1.
day2 = day1 + 1; // ERROR! This will not work!
```

The third statement causes a problem because the expression day1 + 1 results in the integer value 2. The assignment operator then attempts to assign the integer value 2 to the enum variable day2. Because C++ cannot implicitly convert an int to a Day, an error occurs. You can fix this by using a cast to explicitly convert the result to Day, as shown here:

```cpp
day2 = static_cast<Day>(day1 + 1); // This works.
```

## Using an enum Variable to Step Through an Array's Elements

Because enumerators are stored in memory as integers, you can use them as array subscripts. For example, look at the following code.

```cpp
enum Day { MONDAY, TUESDAY, WEDNESDAY, THURSDAY, FRIDAY };
const int NUM_DAYS = 5;
double sales[ NUM_DAYS ];
sales[ MONDAY ] = 1525.0; // Stores 1525.0 in sales[0].
sales[ TUESDAY ] = 1896.5; // Stores 1896.5 in sales[1].
sales[ WEDNESDAY ] = 1975.63; // Stores 1975.63 in sales[2].
sales[ THURSDAY ] = 1678.33; // Stores 1678.33 in sales[3].
sales[ FRIDAY ] = 1498.52; // Stores 1498.52 in sales[4].
```

This code stores values in all five elements of the sales array. Because enumerator values can be used as array subscripts, you can use an enum variable in a loop to step through the elements of an array. However, using an enum variable for this purpose is not as straightforward as using an int variable. This is because you cannot use the ++ or -- operators directly on an enum variable. To understand what I mean, first look at the following code taken from Program 11-11:

```cpp
for ( index = MONDAY; index <= FRIDAY; index++)
{
   cout << "Enter the sales for day "
        << index << ": ";
   cin >> sales[index];
}
```

In this code, index is an int variable used to step through each element of the array. It is reasonable to expect that we could use a Day variable instead, as shown in the following code.

```cpp
Day workDay; // Define a Day variable

// ERROR!! This code will NOT work.
// for ( workDay = MONDAY; workDay <= FRIDAY; workDay++)
{
    cout << "Enter the sales for day "
         << workDay << ": ";
    cin >> sales[ workDay ];
}
```

Notice that the for loop's update expression uses the ++ operator to increment workDay. Although this works fine with an int variable, the ++ operator cannot be used with an enum variable. Instead, you must convert workDay++ to an equivalent expression that will work. The expression workDay++ attempts to do the same thing as:

```cpp
workDay = workDay + 1; // Good idea, but still won't work.
```

However, this still will not work. We have to use a cast to explicitly convert the expression workDay + 1 to the day data type, like this:

```cpp
workDay = static_cast<Day>(workDay + 1);
```

This is the expression that we must use in the for loop instead of workDay++. The corrected for loop looks like this:

```cpp
for ( workDay = MONDAY; workDay <= FRIDAY;
      workDay = static_cast<Day>(workDay + 1))
{
    cout << "Enter the sales for day "
         << workDay << ": ";
    cin >> sales[ workDay ];
}
```

Program 11-12 is a version of Program 11-11 that is modified to use a Day variable to step through the elements of the sales array.

```cpp
// This program demonstrates an enumerated data type.
#include <iostream>
#include <iomanip>
using namespace std;

enum Day { MONDAY, TUESDAY, WEDNESDAY, THURSDAY, FRIDAY };

int main()
{
   const int NUM_DAYS = 5; // The number of days
   double sales[ NUM_DAYS ]; // To hold sales for each day
   double total = 0.0; // Accumulator
   Day workDay; // Loop counter

   // Get the sales for each day.
   for (workDay = MONDAY; workDay <= FRIDAY;
        workDay = static_cast<Day>(workDay + 1))
   {
       cout << "Enter the sales for day "
            << workDay << ": ";
       cin >> sales[workDay];
   }
   // Calculate the total sales.
   for (workDay = MONDAY; workDay <= FRIDAY;
        workDay = static_cast<Day>(workDay + 1))
      total += sales[workDay];
   // Display the total.
   cout << "The total sales are $" << setprecision(2)
        << fixed << total << endl;
   return 0;
}
```

## Program Output with Example Input Shown in Bold

Enter the sales for day 0: **1525.00** [Enter]
Enter the sales for day 1: **1896.50** [Enter]
Enter the sales for day 2: **1975.63** [Enter]
Enter the sales for day 3: **1678.33** [Enter]
Enter the sales for day 4: **1498.52** [Enter]
The total sales are $8573.98

## Using Enumerators to Output Values

As you have already seen, sending an enumerator to cout causes the enumerator's integer value to be displayed. For example, assuming we are using the Day type previously described, the following statement displays 0.

```cpp
cout << MONDAY << endl;
```

If you wish to use the enumerator to display a string such as “Monday,” you’ll have to write code that produces the desired string. For example, in the following code assume that workDay is a Day variable that has been initialized to some value. The switch statement displays the name of a day, based upon the value of the variable.

```cpp
switch(workDay)
{
    case MONDAY : cout << "Monday";
                  break;
    case TUESDAY : cout << "Tuesday";
                   break;
    case WEDNESDAY : cout << "Wednesday";
                     break;
    case THURSDAY : cout << "Thursday";
                    break;
    case FRIDAY : cout << "Friday";
}
```
