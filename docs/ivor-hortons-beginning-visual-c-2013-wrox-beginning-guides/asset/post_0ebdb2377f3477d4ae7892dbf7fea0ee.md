
```cpp
cout << endl << "Enter gas quantity: ";
cin >> gas[count]; // Read gas quantity
cout << "Enter odometer reading: ";
cin >> miles[count]; // Read odometer value

++count;
cout << "Do you want to enter another(y or n)? ";
cin >> indicator;
}
if(count <= 1) // count = 1 after 1 entry completed
{ // ... we need at least 2
cout << endl << "Sorry - at least two readings are necessary.";
return 0;
}

// Output results from 2nd entry to last entry
for(int i = 1; i < count; i++)
{
cout << endl
<< setw(2) << i << ". " // Output sequence number
<< "Gas purchased = " << gas[i] << " gallons" // Output gas
<< " resulted in "
<< (miles[i] - miles[i - 1])/gas[i] << " miles per gallon.";
}
cout << endl;
return 0;
}
```

The program assumes that you fill the tank each time, so the gas bought was the amount used by driving the distance recorded. Here's an example of the output:

```
Enter gas quantity: 12.8
Enter odometer reading: 25832
Do you want to enter another(y or n)? y
Enter gas quantity: 14.9
Enter odometer reading: 26337
Do you want to enter another(y or n)? y
Enter gas quantity: 11.8
Enter odometer reading: 26598
Do you want to enter another(y or n)? n

1.Gas purchased = 14.9 gallons resulted in 33.8926 miles per gallon.
2.Gas purchased = 11.8 gallons resulted in 22.1186 miles per gallon.
```

## How It Works

Because you need to take the difference between two odometer readings to calculate the miles covered for the gas used, you use only the odometer reading from the first pair of input values — you ignore the gas bought in the first instance as that would have been used earlier. During the second period in the output, the traffic must have been really bad — or maybe the parking brake was left on.

The dimensions of the arrays gas and miles that store the input data are determined by the value of the constant, MAX. By changing the value of MAX, you can change the program to accommodate a different maximum number of input values. This technique makes a program flexible in the amount of information that it can handle. Of course, all the program code must be written taking account of the array dimensions, or of any other parameters specified by `const` variables. This presents little difficulty in practice, so there’s no reason not to adopt this approach. You’ll see later how to allocate memory as the program executes, so that you don’t need to fix the memory for data storage in advance.

## Entering the Data

The data values are read in the `while` loop. Because the loop variable `count` can run from 0 to `MAX - 1`, the user cannot enter more values than the array can handle. You initialize `count` and `indicator` to 0 and `'y'` respectively, so the `while` loop is entered at least once. There’s a prompt for each input value and the value is read into the appropriate array element. The element used to store a particular value is determined by `count`, which is 0 for the first input. The array element is specified in the `cin` statement by using `count` as an index, and `count` is then incremented, ready for the next value.

After you enter each value, the program prompts for confirmation that another value is to be entered. The character entered is read into `indicator` and tested in the loop condition. The loop will terminate unless `'y'` or `'Y'` is entered and `count` is less than the specified maximum value, `MAX`.

After the input loop ends (by whatever means), `count` contains one more than the index of the last element entered in each array. (Remember, we increment it after you enter each value.) This is checked to verify that at least two pairs of values were entered. If this wasn’t the case, the program ends with a suitable message because two odometer values are needed to calculate a mileage value.

## Producing the Results

The output is generated in the `for` loop. The control variable `i` runs from 1 to `count-1`, allowing mileage to be calculated as the difference between the current element, `miles[i]`, and the previous element, `miles[i - 1]`. An index value can be any expression evaluating to an integer that represents a legal index for the array in question, which is a value from 0 to one less than the number of elements in the array.

If the value of an index is outside the range of the array elements, you will reference a spurious location that may contain other data, garbage, or even program code. If the reference to such an element is in an expression, you will use some arbitrary value in the calculation, which certainly produces a result that you did not intend. If you are storing a result in an array element using an illegal index, you will overwrite whatever happens to be in that location. When this is part of your program code, the results are catastrophic. If you use illegal index values, there are no warnings produced, either by the compiler or at run time. The only way to guard against this is to code your program to prevent it from happening.

![](img/a15a882028969bf2beb78a417e3d0eec_172_0.png)

## Initializing Arrays

To initialize an array in its definition, you put the initializing values in an initializer list. Here's an example:

```
int engine_size[5] { 200, 250, 300, 350, 400 };
```

The array has the name engine_size and has five elements that each store a value of type int. The values in the initializing list correspond to successive index values, so in this case engine_size[0] has the value 200, engine_size[1] the value 250, engine_size[2] the value 300, and so on.

You must not specify more initializing values than there are elements in the array, but you can include fewer. If there are fewer, the values are assigned to successive elements, starting with the first — which is the one corresponding to index 0. Array elements for which you don't provide a value are initialized with zero. This isn't the same as supplying no initializing list. Without an initializing list, the array elements contain junk values. You can initialize all array elements to zero with an empty initializer list. For example:

```
long data[100] {}; // Initialize all elements to zero
```

You can also omit the dimension of an array, provided you supply initializing values. The number of array elements will be the number of initializing values. For example:

```
int value[] { 2, 3, 4 };
```

This defines an array with three elements that have initial values 2, 3, and 4.

> NOTE The older syntax for initializing arrays has = preceding the initializer list, thus:
> int value[] = { 2, 3, 4 };
> This syntax is still valid so you will come across it from time to time.

## TRY IT OUT Initializing an Array

This example demonstrates that you'll have junk values in arrays that you don't initialize:

```
// Ex4_02.cpp
// Demonstrating array initialization
#include <iostream>
#include <iomanip>
using std::cout;
using std::endl;
using std::setw;
int main()
{
   int value[5] { 1, 2, 3, 4 };
   cout << endl;
   for(int i {}; i < 5; i++)
   cout << setw(12) << value[i];

   cout << endl;
   for(int i {}; i < 5; i++)
   cout << setw(12) << junk[i];

   cout << endl;
   return 0;
}
```

You define two arrays, value and junk. You initialize value in part, and you don't initialize junk at all. The program generates two lines of output, which on my computer look like this:

```
1 2 3 0 0
-858993460 -858993460 -858993460 -858993460 -858993460
```

The second line (corresponding to values of junk[0] to junk[4]) may be different on your PC.

## How It Works

The first three values of the value array are the initializing values, and the last two have the default value of 0. In the case of junk, all the values are meaningless in the context of your program because you didn't provide any initial values.

> NOTE In debug mode bytes in uninitialized variables will be set to 0xcc so the values will not be arbitrary. You can see in the previous output that the uninitialized variable values are all identical because this was compiled in debug mode.

## Using the Range-based for Loop

You have seen that you can use a for loop to iterate over all the elements in an array. The range-based for loop makes this even easier. The loop is easy to understand through an example:

```
double temperatures[] {65.5, 68.0, 75.0, 77.5, 76.4, 73.8, 80.1};
int count {};
for(double t : temperatures)
{
sum += t;
++count;
}
double average = sum/count;
```

This calculates the average of the values in the temperatures array. The parentheses following for contain two things separated by a colon: the first specifies the variable that will access each of the values from the collection specified by the second. The t variable will be assigned the value of each element in the temperatures array in turn before executing the loop body. This accumulates the sum of the array elements . The loop also accumulates the total number of elements in count so the average can be calculated after the loop.
