
7.35 The problem domain is the set of real-world objects, parties, and major events related to a problem.

7.36 Someone who has an adequate understanding of the problem. If you adequately understand the nature of the problem you are trying to solve, you can write a description of the problem domain yourself. If you do not thoroughly understand the nature of the problem, you should have an expert write the description for you.

7.37 Start by identifying all the nouns (including pronouns and noun phrases) in the problem domain description. Each of these is a potential class. Then, refine the list to include only the classes that are relevant to the problem.

7.38 It is often helpful to ask the questions “In the context of this problem, what must the class know? What must the class do?”

7.39 A) Begin by identifying the nouns: doctor, patients, practice, patient, procedure, description, fee, statement, office manager, name, address, and total charge. After eliminating duplicates, objects, and simple data items that can be stored in variables, the remaining list of potential classes is: Doctor, Practice, Patient, Procedure, Statement, and Office manager.
B) The necessary classes for this problem are: Patient, Procedure, and Statement.
C) The Patient class knows the patient’s name and address. The Procedure class knows the procedure description and fee. The Statement class knows each procedure that was performed. The Statement class can calculate total charges.

## Chapter 8

8.1 A) int empNum[100];
- B) double payRate[25];
- C) long miles[14];
- D) string stateCapital[50];
- E) double lightYears[1000];

```
8.2 int readings[-1]; // Size declarator cannot be negative
float measurements[4.5]; // Size declarator must be an integer
int size; // This is not an array
string name[size]; // Size declarator must be a constant
```

8.3 0 through 3

8.4 The size declarator is used in the array definition statement. It specifies the number of elements in the array. A subscript is used to access an individual element in an array.

8.5 Array bounds checking is a safeguard provided by some languages. It prevents a program from using a subscript that is beyond the boundaries of an array. C++ does not perform array bounds checking.

- 8.6 1
- 2
- 3
- 4
- 5

```
#include <iostream>
using namespace std;

int main()
{
    const int NUM_MEN = 10;
    int fish[NUM_MEN], count;

    cout << "Enter the number of fish caught\n";
    cout << "by each fisherman.\n";
    for (int count = 0; count < NUM_MEN; count++)
    {
        cout << "fisherman " << (count+1) << ": ";
        cin >> fish[count];
    }

    cout << "\n\nFish Report\n\n";
    for (int count = 0; count < NUM_MEN; count++)
    {
        cout << "Fisherman #" << count+1 << " caught "
             << fish[count] << " fish.\n";
    }

    return 0;
}
```

- A) int ages[10] = {5, 7, 9, 14, 15, 17, 18, 19, 21, 23};
- B) double temps[7] = {14.7, 16.3, 18.43, 21.09, 17.9, 18.76,
    26.7};
- C) char alpha[8] = {'J', 'B', 'L', 'A', '*', '$', 'H', 'M'};

- A) int numbers[10] = {0, 0, 1, 0, 0, 1, 0, 0, 1, 1};
- The definition is valid.
- B) int matrix[5] = {1, 2, 3, 4, 5, 6, 7};
- The definition is invalid because there are too many values in the initialization list.
- C) double radii[10] = {3.2, 4.7};
- The definition is valid. Elements 2 through 9 will be initialized to 0.0.
- D) int table[7] = {2, , , 27, , 45, 39};
- The definition is invalid. Values cannot be skipped in the initialization list.
- E) char codes[] = {'A', 'X', '1', '2', 's'};
- The definition is valid. The codes array will be allocated space for five characters.
- F) int blanks[];
- The definition is invalid. An initialization list must be provided when an array is implicitly sized.
- G) string suit[4] = {"Clubs", "Diamonds", "Hearts", "Spades"};
- The definition is valid.

No. An entire array cannot be copied in a single statement with the = operator.
The array must be copied element by element.

- A) 10
- B) 3
- C) 6
- D) 14

8.12 0

8.13 10.00
25.00
32.50
50.00
110.00

8.14 1 18 18
2 4 8
3 27 81
4 52 208
5 100 500

```
8.15 typedef int TenInts[10];
```

8.16 The starting address of the array

8.17 ABCDEFGH

```
8.18 The entire program is shown here.

#include <iostream>
using namespace std;

// Function prototype
double avgArray(const int [], int);

int main()
{
    const int SIZE = 10;
    int userNums[SIZE];

    cout << "Enter 10 numbers: ";
    for (int count = 0; count < SIZE; count++)
    {
        cout << "#" << (count + 1) << " ";
        cin >> userNums[count];
    }
    cout << "The average of those numbers is ";
    cout << avgArray(userNums, SIZE) << endl;
    return 0;
}

// Function avgArray
double avgArray(const int array[], int size)
{
    double total = 0.0, average;
    for (int count = 0; count < size; count++)
        total += array[count];
    average = total / size;
    return average;
}
```

```
8.19 int grades[30][10];
```

8.20 24

```
8.21 sales[0][0] = 56893.12;
```

```
8.22 cout << sales[5][3];
```

```
8.23 int settings[3][5] = {{12, 24, 32, 21, 42},
 {14, 67, 87, 65, 90},
 {19, 1, 24, 12, 8}};
```

| 2 | 3 | 0 | 0 |
|---|---|---|---|
| 7 | 9 | 2 | 0 |
| 1 | 0 | 0 | 0 |

```
8.25 void displayArray7(int array[][7], int numRows)
{
 for (int row = 0; row < numRows; row++)
 {
 for (int col = 0; col < 7; col++)
 { cout << array[row][col] << " "; }
 cout << endl;
 }
}
```

```
8.26 int vidNum[50][10][25];
```

```
8.27 vector
```

```
8.28 vector <int> frogs;
vector <float> lizards(20);
vector <char> toads(100, 'Z');
```

```
8.29 vector <int> gators;
vector <double> snakes(10);
gators.push_back(27);
snakes[4] = 12.897;
```

8.30 False

8.31 False

8.32 10
20
50

```
8.33 #include <iostream>
using namespace std;

class Yard
{
private:
 int length, width;
public:
 Yard()
 { length = 0; width = 0; }
 void setLength(int len)
 { length = len; }
 void setWidth(int wide)
 { width = wide; }
 int getLength() {return length;}
 int getWidth() {return width;}
};
```

```
int main()
{
    const int SIZE = 10;
    Yard lawns[SIZE];
    cout << "Enter the length and width of "
         << "each yard.\n";

    for (int count = 0; count < SIZE; count++)
    {
        int input;
        cout << "Yard " << (count + 1) << ":\n";
        cout << "length: ";
        cin >> input;
        lawns[count].setLength(input);
        cout << "width: ";
        cin >> input;
        lawns[count].setWidth(input);
    }

    cout << "\nHere are the yard dimensions.\n";
    for (int yard = 0; yard < SIZE; yard++)
    {
        cout << "Yard " << (yard+1) << " "
             << lawns[yard].getLength() << " X "
             << lawns[yard].getWidth() << endl;
    }
    return 0;
}
```

8.34
```cpp
Product()        // Default constructor
{   description = "";
    partNum = cost = 0;
}

Product(string d, int p, double c)  // Constructor
{   description = d;
    partNum = p;
    cost = c;
}
```

8.35
```cpp
Product items[100];
```

8.36
```cpp
items[0].description = "Claw Hammer";
    items[0].partNum = 547;
    items[0].cost = 8.29;
```

8.37
```cpp
for (int x = 0; x < 100; x++)
{
    cout << items[x].description << endl;
    cout << items[x].partNum << endl;
    cout << items[x].cost << endl << endl;
}
```

8.38
```cpp
Product items[5] = { Product("Screw driver", 621, 1.72),
                      Product("Socket set", 892, 19.97),
                      Product("Claw hammer", 547, 8.29) };
```

8.39
```cpp
struct Measurement
{
    int miles;
    double hours;
};
```

8.40
```cpp
struct Destination
{
    string city;
    Measurement travelTime;
};
```

8.41
```cpp
Destination places[20];
places[4].city = "Tupelo";
places[4].travelTime.miles = 375;
places[4].travelTime.hours = 7.5;
```

## Chapter 9

9.1 The linear search algorithm simply uses a loop to step through each element of an array, comparing each element's value with the value being searched for. The binary search algorithm, which requires the values in the array to be sorted in order, starts searching at the element in the middle of the array. If the middle element's value is greater than the value being searched for, the algorithm next tests the element in the middle of the first half of the array. If the middle element's value is less than the value being searched for, the algorithm next tests the element in the middle of the last half of the array. Each time the array tests an array element and does not find the value being searched for, it eliminates half of the remaining portion of the array. This method continues until the value is found, or there are no more elements to test. The binary search is more efficient than the linear search.

9.2 10,000

9.3 14

9.4 The items frequently searched for can be stored near the beginning of the array.

9.5 True

9.6 Change the > sign in the if statement to a < sign. The line would now read
- if (array[count] < array[count + 1])

9.7 The last value is now in order.

9.8 The first value, in position 0, is now in order.

9.9 selection sort

9.10 A basic operation is one that requires constant time, regardless of the size of the problem that is being solved.

9.11 The worst case complexity function f(n) of an algorithm is a measure of the time required by the algorithm to solve a problem instance of size n that requires the most time.

9.12 Because 10n and 25n differ by a constant factor and constant factors are not significant, the two algorithms are considered to be equivalent in efficiency.

9.13 To say that f(n) is in O(g(n)) means that there exists a positive constant K such that f(n) <= Kg(n) for all n >= 1. This means that for large problem sizes, an algorithm with complexity function f(n) is no worse than one with complexity function g(n).
