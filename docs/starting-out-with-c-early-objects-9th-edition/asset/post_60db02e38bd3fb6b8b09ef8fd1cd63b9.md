
Program 8-13 also illustrates the use of a partially filled array. It allows the sales array to hold up to 20 values and then uses the loop control variable of a while loop to count the actual number of values stored in it as they are read in from the file. The data is read in from the same sales.dat file used by Program 8-12.

## Program 8-13

```
// This program uses a partially-filled array to store monthly sales
// figures for a set of offices. It then finds and displays the total
// sales amount, the average sales amount, and a listing of the offices
// with sales below the average. The data to fill the array is read
// in from a file and the number of data values are counted.
#include <iostream>
#include <fstream> // Needed to use files
#include <iomanip>
using namespace std;

int main()
{
   const int SIZE = 20;
   ifstream dataIn; // Object to read file input
   int numOffices, // Number of data values read in
       count; // Loop counter
   double sales[SIZE], // Array to hold the sales data
          totalSales = 0.0, // Accumulator initialized to zero
          averageSales; // Average sales for all offices

   // Open the data file
   dataIn.open("sales.dat");
   if (!dataIn)
      cout << "Error opening the data file.\n";
   else
   { // Read values from the file and store them in the array.
      // counting them and summing them as they are read in
      count = 0;
      while (count < SIZE && dataIn >> sales[count])
      { totalSales += sales[count];
        count++;
      }
      numOffices = count;
      dataIn.close();

      // Calculate average sales
      averageSales = totalSales / numOffices;

      // Display total and average
      cout << fixed << showpoint << setprecision(2);
      cout << "The total sales are $"
           << setw(9) << totalSales << endl;
      cout << "The average sales are $"
           << setw(9) << averageSales << endl;

      // Display figures for offices performing below the average
      cout << "\nThe following offices have below-average "
           << "sales figures.\n";
   }
}
```

## Program 8-13 (continued)

```
for (int office = 0; office < numOffices; office++)
{   if (sales[office] < averageSales)
    cout << "Office " << setw(2) << (office + 1)
         << " $" << sales[office] << endl;
}
}
return 0;
}
```

## Program Output

```
The total sales are   $899689.00
The average sales are $ 74974.08

The following offices have below-average sales figures.
Office 1 $62458.00
Office 4 $53460.00
Office 5 $35678.00
Office 10 $43550.00
Office 11 $45679.00
```

Let's look at a couple of key points in Program 8-13. First, look at line 29. This line controls the while loop and reads in the data.

```
while (count < SIZE && dataIn >> sales[count])
```

The loop repeats as long as count is less than the size of the array *and* a data value is successfully read in from the file (i.e., the end of the file has not been encountered). The first part of the while loop's test expression, count < SIZE, prevents the loop from writing outside the array boundaries. The second part of the test expression stops the loop if there is no more data in the file to read. Recall from Chapter 4 that the && operator performs short-circuit evaluation, so the second part of the while loop's test expression, dataIn >> sales[count], will be executed only if count is less than SIZE. The sales array defined in line 17 has room to store up to 20 values, but because the data file contains only 12 values, the while loop terminates after reading in these 12 items.

Notice how count, the loop control variable, serves two purposes in addition to controlling execution of the loop. Because it is initialized to zero and is incremented on line 31 once each time the loop iterates, it keeps count of which array position the next item read should be stored in, correctly allowing the 12 values from the sales.dat file to be stored in array positions 0 through 11. It also keeps count of how many values are read in. When the loop terminated in our sample run, count was 12, which equaled the number of items read in.

We said that using an array is particularly helpful when data values need to be looked at more than once. That is exactly what happens in Program 8-13. The statement in line 30 adds each piece of stored data to a total it is accumulating of all the values. This total is later used in line 37 to compute an average. Then, inside the for loop on lines 49 through 53, each stored data item is again examined to compare it to the average and to display it if it is below the average

As you continue to program you will encounter many additional algorithms that require examining data values more than once and you will discover many cases where arrays are a particularly useful way to organize and store data.

## Processing Strings

Strings are internally stored as arrays of characters. They are different from other arrays in that the elements can either be treated as a set of individual characters or can be used as a single entity. The following sample code defines a string object and treats it as a single entity, inputting it and displaying it as a single unit.

```
string name;
cout << "Enter your name: ";
cin >> name;
cout << "Hello, " << name << endl;
```

This is, in fact, how strings are normally treated and processed—as single entities. However, C++ provides the ability to index them with a subscript, like an array, so they can be processed character by character. If "Warren" were entered for the name in the previous code segment, it would be stored in the name string object as shown in Figure 8-11.

## Figure 8-11

| 'W' | 'a' | 'r' | 'r' | 'e' | 'n' |
|---|---|---|---|---|---|
| name | name | name | name | name | name |
| [0] | [1] | [2] | [3] | [4] | [5] |

> **NOTE:** Both string objects and C-strings are stored as characters in contiguous bytes of memory, as shown in Figure 8-11. String literals and C-strings are terminated by placing a '\0', which represents the null terminator, in the byte of memory following the last character of the string. There is no guarantee, however, of how string objects will be implemented. Many versions of C++ do terminate string objects with the null terminator, but it is never safe to assume they will be terminated this way.

If we wanted to process the string character by character, like a regular array, we could do so. For example, the statement

```
cout << name[0]; would print the letter W,
cout << name[1]; would print the letter a, and so forth
```

Program 8-14 illustrates character-by-character string processing. It reads in a string and then counts the number of vowels in the string. The string class member function length is used to determine how many characters are in the string.

## Program 8-14

```
1 // This program illustrates how a string can be processed as an array
2 // of individual characters. It reads in a string, then counts the
3 // number of vowels in the string. It uses the toupper function to
4 // uppercase each letter in the string and the string class function
5 // length() to determine how many characters are in the string.
6 #include <iostream>
7 #include <string> // Needed to use string objects
8 #include <cctype> // Needed for the toupper function
9 using namespace std;
```

## Program 8-14 (continued)

```
10
11 int main()
12 {
13     char ch;
14     int vowelCount = 0;
15     string sentence;
16
17     cout << "Enter any sentence you wish and I will \n"
18         << "tell you how many vowels are in it.\n";
19     getline(cin, sentence);
20
21     for (int pos = 0; pos < sentence.length(); pos++)
22     {
23         // Uppercase a copy of the next character and assign it to ch
24         ch = toupper(sentence[pos]);
25
26         // If the character is a vowel, increment vowelCount
27         switch(ch)
28         {
29             case 'A':
30             case 'E':
31             case 'I':
32             case 'O':
33             case 'U': vowelCount++;
34         }
35
36     cout << "There are " << vowelCount << " vowels in the sentence.\n";
37     return 0;
38 }
```

## Program Output with Example Input Shown in Bold

Enter any sentence you wish and I will
tell you how many vowels are in it.
**The quick brown fox jumped over the lazy dog. [Enter]**
There are 12 vowels in the sentence.

Additional examples of string processing are introduced in Chapter 12.

## 8.7 Using Parallel Arrays

**CONCEPT:** By using the same subscript, you can build relationships between data stored in two or more arrays.

Sometimes it is useful to store related data in two or more arrays. It's especially useful when the related data is of different data types. We did this in Programs 8-6 and 8-7, where the name array stored the names of the 12 months and the days array stored the number of days in a given month. A month name and its number of days were related by having the same subscript. For example, days[3] stored the number of days in the month whose name was stored in month[3].
