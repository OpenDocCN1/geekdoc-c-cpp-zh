
```
int sum = 0;
for (int num = 1; num <= 9; num += 2)
    sum += num * num;
cout << "The sum of the squares of the odd integers \n"
     << "from 1 through 9 is " << sum;
```

```
int count, number, total = 0;
for (count = 0; count < 7; count++)
{
    cout << "Enter a number: ";
    cin >> number;
    total += number;
}
cout << "The total is " << total << endl;
```

```
double x, y, quotient, total = 0.0;
for (x = 1, y = 30; x <= 30; x++, y--)
{
    quotient = x / y;
    total += quotient;
}
cout << "The total is " << total << endl;
```

```
double total = 0.0;
for (int denom = 2; denom <= 1024; denom *= 2)
    total += 1.0 / denom;
cout << "The total of the series is " << total << endl;
```

```
int score, numScores = 0;
double total = 0.0;
cout << "Enter the first test score (or -99 to quit): ";
cin >> score;
while (score != -99)
{
    numScores++;
    total += score;
    cout << "Enter the next test score (or -99 to quit): ";
    cin >> score;
}
if (numScores == 0)
    cout << "No scores were entered." << endl;
else
    cout << "The average of the " << numScores
         << " scores is " << total / numScores << endl;
```

- A) for
- B) do-while
- C) while
- D) while
- E) for

- A) 600 (20 rows with 30 stars in each row)
- B) 220 (20 rows with just 11 stars in each row due to the break statement)

1 3 7 12

- A) An output file is one that a program can write output to.
- B) An input file is one that a program can read input from.

### 5.24 fstream

- 5.25 1. Include the fstream header file needed to perform file input/output.
- 2. Define a file stream object.
- 3. Open the file.
- 4. Use the file.
- 5. Close the file.

5.26 A text file contains data that has been encoded as text, so it can be read with a text editor. A binary file contains binary data that has not been converted to text, so it cannot be viewed with a text editor.

5.27 A sequential access file contains data that can only be accessed in sequential order from beginning to end. A random access file allows direct access to any piece of data without having to read the data that comes before it.

### 5.28 ofstream

### 5.29 ifstream

5.30 C. dataFile << salary;

5.31 The open function needs an argument that is a C-string. Change the third line to outputFile.open(filename.c_str());

```
5.32 for (int num = 1; num <= 10; num++)
outfile << num << endl;
```

## Chapter 6

- 6.1 Function call

- 6.2 Function header

```
6.3 I saw Elsa
Able was I
```

```
6.4 void qualify()
{
    cout << "Congratulations, you qualify for\n";
    cout << "the loan. The annual interest rate\n";
    cout << "is 12%\n";
}

void noQualify()
{
    cout << "You do not qualify. In order to\n";
    cout << "qualify you must have worked on\n";
    cout << "your current job for at least two\n";
    cout << "years and you must earn at least\n";
    cout << "$17,000 per year.\n";
}
```

6.5 Header Prototype Function Call

```
void timesTen(int number)
{
    cout << (number * 10);
}
```

```
void timesTen(int);
```

```
0 0
1 2
2 4
3 6
4 8
5 10
6 12
7 14
8 16
9 18
```

```
0 1.5
1.5 0
0 10
0 1.5
```

```
void showDollars(double pay)
{
    cout << fixed << showpoint << setprecision(2);
    cout << "Your wages are $" << pay << endl;
}
```

6.11 One

```
double distance(double rate, double time)
```

```
int days(int years, int months, int weeks)
```

```
char getKey()
```

```
long lightYears(long miles)
```

6.16 A static local variable's scope is limited to the function in which it is defined. A global variable's scope is the portion of the program from its definition to the end of the program.

- 100
- 50
- 100

- 10
- 11
- 12
- 13
- 14
- 15
- 16
- 17
- 18
- 19

### 6.19 Literals and Constants

```
6.20 Prototype:
void compute(double, int = 5, long = 65536);
Header:
void compute(double x, int y, long z)
```

```
6.21 Prototype:
void calculate(long, &double, int = 47);
Header:
void calculate(long x, double &y, int z)
```

```
6.22
5 10 15
9 10 15
6 15 15
4 11 16
```

```
6.23
0 00
Enter two numbers: 12 14
12 140
14 15-1
14 15-1
```

6.24 Different parameter lists

6.25 1.2

6.26 30

## Chapter 7

- 7.1 B
- 7.2 A
- 7.3 C

```
7.4 class Date
{
private:
int month;
int day;
int year;
public:
void setDate(int m, int d, int y)
{
month = m; day = d; year = y;
}
int getMonth()
{ return month; }
int getDay()
{ return day; }
int getYear()
{ return year; }
}
```

Alternately these could be separate setMonth, setDay, and setYear member functions to validate and set each component of the date separately.

7.5 A constructor is automatically called when the class object is created. It is useful for initializing member variables or performing setup operations.

- 7.6 A
- 7.7 A

```
7.8 classAct sally(25);
```

- 7.9 True
- 7.10 False
- 7.11 B
- 7.12 False

7.13 50
50
20

7.14 4
7
goodbye
goodbye

- 7.15 D
- 7.16 A
- 7.17 B

7.18 False. They can be both passed to functions and returned by functions.

7.19 False. Passing it by value will ensure it is not changed, but it is best to pass it as a constant reference.

- 7.20 D

```
7.21 class Circle
{
 private:
   double radius;    // In inches
 public:
   void setRadius(double r)
   { radius = r; }
   double getArea()  // In sq. in.
   { return (3.14159 * radius * radius); }
}
```

```
7.22 class Pizza
{
 private:
   double price;
   Circle size;
 public:
   void setPrice(double p)
   { price = p; }
   void setSize(double r)
   { size.setRadius(r); }
   double costPerSqIn()
   { return (price / size.getArea()); }
}
```

```
7.23 Other prices and sizes could be used.
Pizza myPizza;
myPizza.setPrice(12.99);
myPizza.setSize(14);
cout << "Price per square inch $" << myPizza.costPerSqIn();
```

7.24 The BasePay class declaration would reside in Basepay.h
The BasePay member function definitions would reside in Basepay.cpp
The overtime class declaration would reside in overtime.h
The overtime member function declarations would reside in overtime.cpp

7.25 Basepay.h and Overtime.h

```
7.26 struct Student
{
   int id,
   entryYear;
   double gpa;
};
Student s1(1234, 2008, 3.41);
Student s2(5678, 2010);
```

```
7.27 struct Account
{
   string acctNum;
   double acctBal,
           intRate,
   avgBal;
};
Account(string num, double bal, double rate, double avg)
{
   acctNum = num; acctBal = bal;
   intRate = rate; avgBal = avg;
}
Account savings("ACZ421237", 4512.59, .04, 4217.07);
```

```
7.28 #include <iostream>
#include <string>
using namespace std;
struct MovieInfo
{
   string name,
   director;
   int year;
};
int main()
{
   MovieInfo movie;
   cout << " Enter the following information about your "
   << " favorite movie.\n" << "Name: ";
   getline(cin, movie.name);
   cout << "Director: ";
   getline(cin, movie.director);
   cout << "Year of Release: ";
   cin >> movie.year;
   cout << "\nHere is information on your favorite movie:\n";
   cout << "Name: " << movie.name << endl;
   cout << "Director: " << movie.director << endl;
   cout << "Year of Release: " << movie.year << endl;
   return 0;
}
```

```
7.29 struct Location
{
    double latitude,
           longitude,
           height;
};
```

```
7.30 struct City
{
    string cityName;
    Location position;
};
City destination;
```

```
7.31 destination.cityName = "Tupelo";
destination.position.latitude = 34.28; // degrees north
destination.position.longitude = -88.77; // degrees west
destination.position.height = 361.0; // ft. above sea level
```

```
7.32 void showRect(Rectangle r)
{
    cout << r.length << endl;
    cout << r.width << endl;
}
```

```
7.33 void getRect(Rectangle &r)
{
    cout << "Width: ";
    cin >> r.width;
    cout << "Length: ";
    cin >> r.length;
}
```

```
7.34 Rectangle getRect() // Function return type is a Rectangle structure
{
    Rectangle r;
    cout << "Width: ";
    cin >> r.width;
    cout << "Length: ";
    cin >> r.length;
    return r;
}
```

7.35 The problem domain is the set of real-world objects, parties, and major events related to a problem.

7.36 Someone who has an adequate understanding of the problem. If you adequately understand the nature of the problem you are trying to solve, you can write a description of the problem domain yourself. If you do not thoroughly understand the nature of the problem, you should have an expert write the description for you.

7.37 Start by identifying all the nouns (including pronouns and noun phrases) in the problem domain description. Each of these is a potential class. Then, refine the list to include only the classes that are relevant to the problem.

7.38 It is often helpful to ask the questions “In the context of this problem, what must the class know? What must the class do?”

- 7.39 A) Begin by identifying the nouns: doctor, patients, practice, patient, procedure, description, fee, statement, office manager, name, address, and total charge. After eliminating duplicates, objects, and simple data items that can be stored in variables, the remaining list of potential classes is: Doctor, Practice, Patient, Procedure, Statement, and Office manager. B) The necessary classes for this problem are: Patient, Procedure, and Statement. C) The Patient class knows the patient’s name and address. The Procedure class knows the procedure description and fee. The Statement class knows each procedure that was performed. The Statement class can calculate total charges.

## Chapter 8

- 8.1 A) int empNum[100]; B) double payRate[25]; C) long miles[14]; D) string stateCapital[50]; E) double lightYears[1000];

```
8.2 int readings[-1]; // Size declarator cannot be negative
float measurements[4.5]; // Size declarator must be an integer
int size;
string name[size]; // This is not an array
// Size declarator must be a constant
```

8.3 0 through 3

8.4 The size declarator is used in the array definition statement. It specifies the number of elements in the array. A subscript is used to access an individual element in an array.

8.5 Array bounds checking is a safeguard provided by some languages. It prevents a program from using a subscript that is beyond the boundaries of an array. C++ does not perform array bounds checking.

- 8.6 1
- 2
- 3
- 4
- 5
