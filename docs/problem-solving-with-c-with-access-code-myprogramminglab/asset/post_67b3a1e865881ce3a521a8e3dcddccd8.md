
## Testing input_data

Every function should be tested in a program in which it is the only untested function. The function input_data includes a call to the function get_total. Therefore, we should test get_total in a driver program of its own. Once get_total has been completely tested, we can use it in a program, like the one in Display 7.6, to test the function input_data.

When testing the function input_data, we should include tests with all possible kinds of production figures for a plant. We should include a plant that has no production figures (as we did for plant 4 in Display 7.6); we should include a test for a plant with only one production figure (as we did for plant 3 in Display 7.6); and we should include a test for a plant with more than one production figure (as we did for plants 1 and 2 in Display 7.6). We should test for both nonzero and zero production figures, which is why we included a 0 in the input list for plant 2 in Display 7.6.

## Algorithm Design for scale

The function scale changes the value of each indexed variable in the array production so that it shows the number of asterisks to print out. Since there should be one asterisk for every 1000 units of production, the value of each indexed variable must be divided by 1000.0. Then to get a whole number of asterisks, this number is rounded to the nearest integer. This method can be used to scale the values in any array of any size, so the function declaration for scale, shown in Display 7.5 and repeated here, is stated in terms of an arbitrary array a of some arbitrary size:

```
void scale(int a[ ], int size);
//Precondition: a[0] through a[size - 1] each has a
//nonnegative value.
//Postcondition: a[i] has been changed to the number of 1000s
//(rounded to an integer) that were originally in a[i], for
//all i such that 0 <= i <= size - 1.
```

When the function scale is called, the array parameter a will be replaced by the array production, and the formal parameter size will be replaced by NUMBER_OF_PLANTS so that the function call looks like the following:

```
scale(production, NUMBER_OF_PLANTS);
```

The algorithm for the function scale is as follows:

```
for (int index = 0; index < size; index++)
```

Divide the value of a[index] by 1000 and round the result to the nearest whole number; the result is the new value of a[index].

## Coding for scale

The algorithm for scale translates into the C++ code given next, where round is a function we still need to define. The function round takes one argument of type double and returns a type int value that is the integer nearest to its argument; that is, the function round will round its argument to the nearest whole number.

## DISPLAY 7.6 Test of Function input_data (part 1 of 3)

```
//Tests the function input_data.
#include <iostream>
const int NUMBER_OF_PLANTS = 4;

void input_data(int a[], int last_plant_number);
//Precondition: last_plant_number is the declared size of the array a.
//Postcondition: For plant_number = 1 through last_plant_number:
//a[plant_number-1] equals the total production for plant number plant_number.

void get_total(int& sum);
//Reads nonnegative integers from the keyboard and
//places their total in sum.

int main()
{
using namespace std;
int production[NUMBER_OF_PLANTS];
char ans;

do
{
input_data(production, NUMBER_OF_PLANTS);
cout << endl
<< "Total production for each"
<< " of plants 1 through 4:\n";
for (int number = 1; number <= NUMBER_OF_PLANTS; number++)
cout << production[number - 1] << " ";

cout << endl
<< "Test Again?(Type y or n and Return): ";
cin >> ans;
} while ((ans != 'N') && (ans != 'n'));

cout << endl;

return 0;
}
//Uses iostream:
void input_data(int a[], int last_plant_number)
{
using namespace std;
for (int plant_number = 1;
plant_number <= last_plant_number; plant_number++)
{
cout << endl
<< "Enter production data for plant number "
<< plant_number << endl;
get_total(a[plant_number - 1]);
}
}

//Uses iostream:
void get_total(int& sum)
{
    using namespace std;
    cout << "Enter number of units produced by each department.\n"
         << "Append a negative number to the end of the list.\n";

    sum = 0;
    int next;
    cin >> next;
    while (next > 0)
    {
        sum = sum + next;
        cin >> next;
    }

    cout << "Total = " << sum << endl;
}
```

## Sample Dialogue

Enter production data for plant number 1.
Enter number of units produced by each department.
Append a negative number to the end of the list.
1 2 3 -1
Total = 6

Enter production data for plant number 2.
Enter number of units produced by each department.
Append a negative number to the end of the list.
0 2 3 -1
Total = 5

Enter production data for plant number 3.
Enter number of units produced by each department.
Append a negative number to the end of the list.
2 -1
Total = 2

## DISPLAY 7.6 Test of Function input_data (part 3 of 3)

```
Enter production data for plant number 4.
Enter number of units produced by each department.
Append a negative number to the end of the list.
-1
Total = 0

Total production for each of plants 1 through 4:
6 5 2 0
Test Again?(Type y or n and Return): n
```

```
void scale(int a[], int size)
{
   for (int index = 0; index < size; index++)
      a[index] = round(a[index]/1000.0 );
}
```

Notice that we divided by 1000.0, not by 1000 (without the decimal point). If we divided by 1000, we would have performed integer division. For example, 2600/1000 would give the answer 2, but 2600/1000.0 gives the answer 2.6. It is true that we want an integer for the final answer after rounding, but we want 2600 divided by 1000 to produce 3, not 2, when it is rounded to a whole number.

We now turn to the definition of the function rounding, which rounds its argument to the nearest integer. For example, round(2.3) returns 2, and round(2.6) returns 3. The code for the function round, as well as that for scale, is given in Display 7.7. The code for round may require a bit of explanation.

The function round uses the predefined function floor from the library with the header file cmath. The function floor returns the whole number just below its argument. For example, floor(2.1) and floor(2.9) both return 2. To see that round works correctly, let's look at some examples. Consider round(2.4). The value returned is

```
floor(2.4 + 0.5)
```

which is floor(2.9), and that is 2.0. In fact, for any number that is greater than or equal to 2.0 and strictly less than 2.5, that number plus 0.5 will be less than 3.0, and so floor applied to that number plus 0.5 will return 2.0. Thus, round applied to any number that is greater than or equal to 2.0 and strictly less than 2.5 will return 2. (Since the function declaration for round specifies that the type for the value returned is int, the computed value of 2.0 is type cast to the integer value 2 without a decimal point using static_cast<int>.)

Now consider numbers greater than or equal to 2.5, for example, 2.6. The value returned by the call round(2.6) is

```
floor(2.6 + 0.5)
```

## DISPLAY 7.7 The Function scale

```
//Demonstration program for the function scale.
#include <iostream>
#include <cmath>

void scale(int a[], int size);
//Precondition: a[0] through a[size - 1] each has a nonnegative value.
//Postcondition: a[i] has been changed to the number of 1000s (rounded to
//an integer) that were originally in a[i], for all i such that 0 <= i <= size - 1.

int round(double number);
//Precondition: number >= 0.
//Returns number rounded to the nearest integer.

int main( )
{
    using namespace std;
    int some_array[4], index;
    cout << "Enter 4 numbers to scale: ";
    for (int index = 0; index < 4; index++)
        cin >> some_array[index];
    scale(some_array, 4);
    cout << " Values scaled to the number of 1000s are: ";
    for (int index = 0; index < 4; index++)
        cout << some_array[index] << " ";
    cout << endl;
    return 0;
}

void scale(int a[], int size)
{
    for (int index = 0; index < size; index++)
        a[index] = round(a[index]/1000.0);
}

//Uses cmath:
int round(double number)
{
    using namespace std;
    return static_cast<int>(floor(number + 0.5));
}
```

## Sample Dialogue

Enter 4 numbers to scale: 2600 999 465 3501
Values scaled to the number of 1000s are: 3 1 0 4
