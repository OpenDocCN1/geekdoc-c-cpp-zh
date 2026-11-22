# Checkpoint

+   1 Define the following arrays:
+   A) empNums, a 100-element array of ints
+   B) payRates, a 25-element array of floats
+   C) miles, a 14-element array of longs
+   D) cityName, a 26-element array of string objects
+   E) lightYears, a 1,000-element array of doubles

+   2 What's wrong with the following array definitions?
+   int readings[-1];
+   float measurements[4.5];
+   int size;
+   string names[size];

+   3 What would the valid subscript values be in a four-element array of doubles?

+   4 What is the difference between an array's size declarator and a subscript?

+   5 What is "array bounds checking"? Does C++ perform it?

+   6 What is the output of the following code?
+   int values[5], count;
+   for (count = 0; count < 5; count++)
+   values[count] = count + 1;
+   for (count = 0; count < 5; count++)
+   cout << values[count] << endl;

+   7 The following program skeleton contains a 20-element array of ints called fish. When completed, the program should ask how many fish were caught by fishermen 1 through 20, and store this data in the array. Complete the program.
+   #include <iostream>
+   using namespace std;
+   int main()
+   {
+   const int NUM_FISH = 20;
+   int fish[NUM_FISH];
+   // You must finish this program. It should ask how
+   // many fish were caught by fishermen 1-20, and
+   // store this data in the array fish.
+   return 0;
+   }

# Array Initialization

CONCEPT: Arrays may be initialized when they are defined.

Like regular variables, C++ allows you to initialize an array's elements when you create the array. Here is an example:

```
const int MONTHS = 12;
int days[MONTHS] = {31, 28, 31, 30, 31, 30, 31, 31, 30, 31, 30, 31};
```