```
6 {
7   ifstream input;
8   // Open a file
9   input.open("numbers.txt");
10
11   int score1, score2, score3;
12
13   // Read data
14   input >> score1;
15   input >> score2;
16   input >> score3;
17
18   cout << "Total score is " << score1 + score2 + score3 << endl;
19
20   // Close file
21   input.close();
22
23   cout << "Done" << endl;
24
25   return 0;
26
27 }
```

Total score is 185
Done

Since `ifstream` is defined in the `fstream` header file, line 2 includes this header file. You can simplify the statements in lines 15–17 using the following one statement:

`input >> score1 >> score2 >> score3;`

+   4.28 How do you create an object for reading data from file test.txt? How do you create an object for writing data to file test.txt?
+   
+   4.29 Can you replace the statements in lines 7–10 in Listing 4.10 using one statement?
+   
+   4.30 What happens if the file already exists when you open a file for output?

# KEY TERMS

+   ASCII code 142                 escape sequence 145
+   char type 142                    instance function 155
+   empty string 155                 substring operator 155
+   encoding 142                     whitespace character 143
+   escape character 143

# CHAPTER SUMMARY

+   1. C++ provides the mathematical functions `sin`, `cos`, `tan`, `asin`, `acos`, `atan`, `exp`, `log`, `log10`, `pow`, `sqrt`, `ceil`, `floor`, `min`, `max`, and `abs` for performing mathematical functions.
+   
+   2. Character type (`char`) represents a single character.