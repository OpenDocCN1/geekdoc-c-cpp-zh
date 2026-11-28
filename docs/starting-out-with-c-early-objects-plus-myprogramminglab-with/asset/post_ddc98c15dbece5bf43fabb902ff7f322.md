
string name;
cout << "Enter your name: ";
cin >> name;
cout << "Hello, " << name << endl;

This is, in fact, how strings are normally treated and processed—as single entities. However, C++ provides the ability to index them with a subscript, like an array, so they can be processed character by character. If "Warren" were entered for the name in the previous code segment, it would be stored in the name string object as shown in Figure 8-11.

### Figure 8-11

| 'W' | 'a' | 'r' | 'r' | 'e' | 'n' |
|---|---|---|---|---|---|
| name | name | name | name | name | name |
| [0] | [1] | [2] | [3] | [4] | [5] |

> NOTE: Both string objects and C-strings are stored as characters in contiguous bytes of memory, as shown in Figure 8-11. String literals and C-strings are terminated by placing a '\0', which represents the null terminator, in the byte of memory following the last character of the string. There is no guarantee, however, how string objects will be implemented. Many versions of C++ do terminate string objects with the null terminator, but it is never safe to assume they will be terminated this way.

If we wanted to process the string character by character, like a regular array, we could do so. For example the statement

```
cout << name[0]; would print the letter W,
cout << name[1]; would print the letter a, and so forth
```

Program 8-12 illustrates character by character string processing. It reads in a string and then counts the number of vowels in the string. The string class member function length is used to determine how many characters are in the string.

### Program 8-12

```
1 // This program illustrates how a string can be processed as an array
2 // of individual characters. It reads in a string, then counts the
3 // number of vowels in the string. It uses the toupper function to
4 // uppercase each letter in the string and the string class member
5 // function length() to determine how many characters are in the string.
6 #include <iostream>
7 #include <string> // Needed to use string objects
8 #include <cctype> // Needed for the toupper function
9 using namespace std;
10
11 int main()
12 {
13 char ch;
14 int vowelCount = 0;
15 string sentence;
16 cout << "Enter any sentence you wish and I will \n"
17 << "tell you how many vowels are in it.\n";
18 getline(cin, sentence);
19
20 for (int pos = 0; pos < sentence.length(); pos++)
21 {
22 // Uppercase a copy of the next character and assign it to ch
23 ch = toupper(sentence[pos]);
24
25 // If the character is a vowel, increment vowelCount
26 switch(ch)
27 {
28 case 'A':
29 case 'E':
30 case 'I':
31 case 'O':
32 case 'U': vowelCount++;
33 }
34 }
35 cout << "There are " << vowelCount << " vowels in the sentence.\n";
36 return 0;
37 }
```

**Program Output with Example Input Shown in Bold**
Enter any sentence you wish and I will
tell you how many vowels are in it.
**The quick brown fox jumped over the lazy dog.**[Enter]
There are 12 vowels in the sentence.

Additional examples of string processing are introduced in Chapter 12.

## 8.6 Using Parallel Arrays

**CONCEPT:** By using the same subscript, you can build relationships between data stored in two or more arrays.

Sometimes it is useful to store related data in two or more arrays. It's especially useful when the related data is of different data types. We did this in Programs 8-6 and 8-7, where the name array stored the names of the 12 months and the days array stored the number of days in a given month. A month name and its number of days were related by having the same subscript. For example, days[3] stored the number of days in the month whose name was stored in month[3]. When data items stored in two or more arrays are related in this fashion, the arrays are called *parallel arrays*. Program 8-13, which is a variation of the payroll program, uses parallel arrays. An int array stores the hours worked by each employee, and a double array stores each employee's hourly pay rate.

### Program 8-13

```
// This program stores employee hours worked
// and hourly pay rates in two parallel arrays.
#include <iostream>
#include <iomanip>
using namespace std;

int main()
{
   const int NUM_EMPS = 5;
   int index;
   int hours[NUM_EMPS];        // Define 2 parallel arrays
   double payRate[NUM_EMPS];
   double grossPay;

   // Get employee work data
   cout << "Enter the hours worked and hourly pay rates of "
        << NUM_EMPS << " employees.\n";
   for (index = 0; index < NUM_EMPS; index++)
   {
      cout << "Hours worked by employee #" << (index + 1) << ": ";
      cin >> hours[index];
      cout << "Hourly pay rate for employee #" << (index + 1) << ": ";
      cin >> payRate[index];
   }

   // Display the data
   cout << "\nHere is the gross pay for each employee:\n";
   cout << fixed << showpoint << setprecision(2);
   for (index = 0; index < NUM_EMPS; index++)
   {
      grossPay = hours[index] * payRate[index];
      cout << "Employee #" << (index + 1);
      cout << ": $ " << setw(7) << grossPay << endl;
   }
   return 0;
}
```

### Program Output with Example Input Shown in Bold

Enter the hours worked and hourly pay rates of 5 employees.
Hours worked by employee #1: **10**[Enter]
Hourly pay rate for employee #1: **9.75**[Enter]
Hours worked by employee #2: **15**[Enter]
Hourly pay rate for employee #2: **8.62**[Enter]
Hours worked by employee #3: **20**[Enter]
Hourly pay rate for employee #3: **10.50**[Enter]
Hours worked by employee #4: **40**[Enter]
Hourly pay rate for employee #4: **18.75**[Enter]
Hours worked by employee #5: **40**[Enter]
Hourly pay rate for employee #5: **15.65**[Enter]

Here is the gross pay for each employee:
Employee #1: $ 97.50
Employee #2: $ 129.30
Employee #3: $ 210.00
Employee #4: $ 750.00
Employee #5: $ 626.00

Notice in the loops that the same subscript is used to access both arrays. That's because the data for a particular employee is stored in the same relative position in each array. For example, the hours worked by employee #1 are stored in hours[0], and the same employee's pay rate is stored in payRate[0]. The subscript relates the data in both arrays. This concept is illustrated in Figure 8-12.

### Figure 8-12

![](img/9245f44394d422ccff065269d9e9978e_559_0.png)

## Checkpoint

- 8.8 Define the following arrays:
  - A) ages, a 10-element array of ints initialized with the values 5, 7, 9, 14, 15, 17, 18, 19, 21, and 23
  - B) temps, a 7-element array of doubles initialized with the values 14.7, 16.3, 18.43, 21.09, 17.9, 18.76, and 26.7
  - C) alpha, an 8-element array of chars initialized with the values 'J', 'B', 'L', 'A', 'z', '$', 'H', and 'M'

- 8.9 Indicate if each of the following array definitions is valid or invalid. (If a definition is invalid, explain why.)
  - A) int numbers[10] = { 0, 0, 1, 0, 0, 1, 0, 0, 1, };
  - B) int matrix[5] = {1, 2, 3, 4, 5, 6, 7};
  - C) double radi[10] = {3.2, 4.7};
  - D) int table[7] = {2, , , 27, , 45, 39};
  - E) char codes[] = {'A', 'X', '!', '2', 's'};
  - F) int blanks[];
  - G) string suit[4] = {"Clubs", "Diamonds", "Hearts", "Spades"};

### 8.10 Given the following array definitions

```
double array1[4] = {1.2, 3.2, 4.2, 5.2};
double array2[4];
```

will the following statement work? If not, why?

```
array2 = array1;
```

### 8.11 Given the following array definition:

```
int values[] = {2, 6, 10, 14};
```

what do each of the following display?

- A) cout << values[2];
- B) cout << ++values[0];
- C) cout << values[1]++;
- D) x = 2;
    cout << values[++x];

### 8.12 Given the following array definition

```
int nums[5] = {1, 2, 3};
```

what will the following statement display?

```
cout << nums[3];
```

### 8.13 What is the output of the following code?

```
double balance[5] = {100.0, 250.0, 325.0, 500.0, 1100.0};
const double INT_RATE = 0.1;

cout << fixed << showpoint << setprecision(2);
for (int count = 0; count < 5; count++)
    cout << (balance[count] * INT_RATE) << endl;
```

### 8.14 What is the output of the following code?

```
const int SIZE = 5;
int count;
int time[SIZE] = {1, 2, 3, 4, 5},
    speed[SIZE] = {18, 4, 27, 52, 100},
    dist[SIZE];

for (count = 0; count < SIZE; count++)
    dist[count] = time[count] * speed[count];

for (count = 0; count < SIZE; count++)
{
    cout << time[count] << " ";
    cout << speed[count] << " ";
    cout << dist[count] << endl;
}
