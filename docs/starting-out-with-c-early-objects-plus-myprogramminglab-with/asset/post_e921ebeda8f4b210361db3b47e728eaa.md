
## Testing for File Open Errors

Under certain circumstances, the open member function will not work. For example, the following code will fail if the file info.txt does not exist or cannot be found in the expected directory:

```
fstream inputFile;
inputFile.open("info.txt");
```

Fortunately, there is a way to determine whether the open member function successfully opened the file. After you call the open member function, you can test the file stream object as if it were a Boolean expression. Program 5-22 shows how to do this.

## Program 5-22

```
1 // This program tests for file open errors.
2 #include <iostream>
3 #include <fstream> // Needed to use files
4 using namespace std;
5
6 int main()
7 {
8    ifstream inputFile;
9    int number;
10
11   // Attempt to open the input file
12   inputFile.open("ListOfNumbers.txt");
13
14   // If the file successfully opened, process it
15   if (inputFile)
16   {
17      // Read the numbers from the file and display them
18      while (inputFile >> number)
19         cout << number << endl;
20
21      // Close the file
22      inputFile.close();
23   }
24   else // The file could not be found and opened
25   {
26      // Display an error message
27      cout << "Error opening the file.\n";
28   }
29
30   return 0;
}
```

Program Output (when ListOfNumbers.txt does not exist)
Error opening the file.

Let's take a closer look at certain parts of the code. Line 12 calls the open member function to open the file ListOfNumbers.txt and associate it with the ifstream object named inputFile. Then the if statement in line 15 tests the value of inputFile as if it were a Boolean expression. When tested this way, inputFile will give a true value if the file was successfully opened. Otherwise it will give a false value. As the example output shows, the program displays an error message if it could not open the file.

Another way to detect a failed attempt to open a file is with an ifstream class member function named fail, as shown in the following code:

```cpp
ifstream inputFile;
inputFile.open("customers.txt");

if (inputFile.fail())
    cout << "Error opening file.\n";
else
{
    // Process the file
}
```

The fail member function returns true when an attempted file operation fails (i.e., is unsuccessful), and returns false otherwise. When using file I/O, it is good idea to always test the file stream object to make sure the file was opened successfully before attempting to use it. If the file could not be opened, the user should be informed and appropriate action taken by the program.

## Letting the User Specify a Filename

In each of the previous examples, the name of the file being opened is hard-coded as a string literal into the program. In many cases, however, you will want to let the user specify the name of the file to be used.

In standard C++, a file stream object's open member function will not accept a string object as an argument. It requires you to pass the name of the file as a C-string, which you recall is an array of characters terminated by the null character. String literals are stored in memory as C-strings (which explains why you can pass them to the open function), but string objects are not.

Fortunately, string objects have a member function named c_str that returns a copy of the object's contents formatted as a null-terminated C-string. You call the function like this:

```cpp
stringObject.c_str()
```

where stringObject is the name of the string object. Program 5-23 shows an example of how to use the function. This is a modified version of Program 5-22 that prompts the user to enter the name of the file. In line 15, the name the user enters is stored in a string object named filename. In line 18, the value returned from filename.c_str() is passed as an argument to the open function.

## Program 5-23

```cpp
1 // This program lets the user enter a filename.
2 #include <iostream>
3 #include <string>
4 #include <fstream> // Needed to use files
5 using namespace std;
6
int main()
{
   ifstream inputFile;
   string filename;
   int number;

   // Get the filename from the user
   cout << "Enter the filename: ";
   cin >> filename;

   // Open the input file
   inputFile.open(filename.c_str());

   // If the file successfully opened, process it
   if (inputFile)
   {
      // Read the numbers from the file and display them
      while (inputFile >> number)
         cout << number << endl;

      // Close the file.
      inputFile.close();
   }
   else
   {
      // Display an error message
      cout << "Error opening the file.\n";
   }

   return 0;
}
```

**Program Output with Example Input Shown in Bold**
Enter the filename: **myData.txt**[Enter]
100
125
150
150
200

- **Checkpoint**
- 5.23 A) What is an output file? B) What is an input file?
- 5.24 What header file must be included in a program to use files?
- 5.25 What five steps must be taken when a file is used by a program?
- 5.26 What is the difference between a text file and a binary file?
- 5.27 What is the difference between sequential access and random access?
- 5.28 What type of file stream object do you create if you want to write data to a file?
- 5.29 What type of file stream object do you create if you want to read data from a file?

5.30 Assuming dataFile is an ofstream object associated with a disk file named payroll.dat, which of the following statements would write the value of the salary variable to the file?
A) cout << salary; C) dataFile << salary;
B) ofstream << salary; D) payroll.dat << salary;

5.31 The following code has an error. Can you correct it?
ofstream outputFile;
string filename = "numbers.txt";
outputFile.open(filename);

5.32 Assume you have an output file named numbers.txt that is open and associated with an ofstream object named outfile. Write a program segment that uses a for loop to write the numbers 1 through 10 to the file.

## Focus on Testing and Debugging: Creating Good Test Data

CONCEPT: Thorough testing of a program requires good test data.

Once a program has been designed, written in a programming language, and found to compile and link without errors, it must be thoroughly tested to find any logic errors and to ensure that it works correctly according to the original problem specification. When it comes to creating test data, quality is more important than quantity. That is, a small set of good test cases can provide more information about how a program works than twice as many cases that are not carefully thought out. Each test case should be designed to test a different aspect of the program, and you should always know what each test set you use is checking for. To illustrate this, look at Program 5-24. It uses a sentinel-controlled loop to average two test scores for each student in the class, where all test scores are between 0 and 100. The program compiles, links, and runs. But it contains several logic errors.

## Program 5-24

```cpp
1 // This program attempts to average 2 test scores for each
2 // student in a class. However, it contains logic errors.
3
4 #include <iostream>
5 #include <string>
6 #include <iomanip>
7 using namespace std;
8
9 int main()
10 {
11 string name; // Student first name
12
13 int count = 1, // Student counter
14 score, // An individual score read in
15 totalScore = 0; // Total of a student's 2 scores
16 double average; // Average of a student's 2 scores
17
18  cout << fixed << showpoint << setprecision(1);
19  cout << "Enter the first name of student " << count
20       << " (or Q to quit): ";
21  cin >> name;
22  while (name != "Q" && name != "q")
23  {
24     // Get and validate the first score
25     cout << "Enter score 1: ";
26     cin >> score;
27     if (score < 0 || score > 100)
28     {
29        cout << "Score must be between 0 and 100. Please reenter: ";
30        cin >> score;
31     }
32     totalScore += score;     // Add the first score onto the total
33
34     // Get and validate the second score
35     cout << "Enter score 2: ";
36     cin >> score;
37     if (score < 0 || score > 100)
38     {
39        cout << "Score must be between 0 and 100. Please reenter: ";
40        cin >> score;
41     }
42     totalScore += score;     // Add the second score onto the total
43
44     // Calculate and print average
45     average = totalScore / 2;
46     cout << name << setw(6) << average << endl;
47
48     // Get the next student name
49     cout << "Enter the first name of student " << count++
50          << " (or Q to quit): ";
51     cin >> name;
52 }
53 return 0;
}
```

## Table 5-2 Preliminary Test Plans for Program 5-24

| Name | Score 1 | Score 2 | Expected Outcome |
|---|---|---|---|
| Mary Q | 80 | 80 | 80.0 program quits |
| Bill Q | 70 | 80 | 75.0 program quits |
| Tom q | 80 | 90 | 85.0 program quits |
| Sam q | -1 then 1 | 999 then 99 | 50.0 program quits |
