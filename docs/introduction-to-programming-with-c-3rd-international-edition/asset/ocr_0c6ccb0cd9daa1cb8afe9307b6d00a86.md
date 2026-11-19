# 4.11.1 Writing to a File

To write data to a file, first declare a variable of the ofstream type:

```
ofstream output;
```

To specify a file, invoke the open function from output object as follows:

```
output.open("numbers.txt");
```

This statement creates a file named numbers.txt. If this file already exists, the contents are destroyed and a new file is created. Invoking the open function is to associate a file with the stream. In Chapter 13, you will learn how to check whether a file exists before creating the file.

Optionally, you can create a file output object and open the file in one statement like this:

```
ofstream output("numbers.txt");
```

To write data, use the stream insertion operator (<<) in the same way that you send data to the cout object. For example,

```
output << 95 << " " << 56 << " " << 34 << endl;
```

This statement writes numbers 95, 56, and 34 to the file. Numbers are separated spaces, as shown in Figure 4.3.

```
output << 95 << " " << 56 << " " << 34 << endl;
```

![](bbox=[0.2, 0.47, 0.5, 0.52])

Figure 4.3 The output stream sends data to the file.

After you are done with the file, invoke the close function from output as follows:

```
output.close();
```

Invoking the close function is necessary to ensure the data is written to the file before the program exits.

Listing 4.9 gives the complete program for writing data to a file.

# Listing 4.9 SimpleFileOutput.cpp

```
1 #include <iostream>
2 #include <fstream>
3
4 using namespace std;
5
6 int main()
7 {
8    ofstream output;
9
10   // Create a file
11  output.open("numbers.txt");
12
13  // Write numbers
14  output << 95 << " " << 56 << " " << 34;
15
16  // close file
17  output.close();
18 }
```