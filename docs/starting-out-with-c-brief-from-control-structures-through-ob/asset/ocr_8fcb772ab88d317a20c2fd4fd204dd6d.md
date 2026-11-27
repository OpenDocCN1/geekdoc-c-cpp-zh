```
Program Screen Output
Now writing data to the file.
Done.
Output to File demofile.txt
Bach
Beethoven
Mozart
Schubert
```

# Reading Data from a File

The `>>` operator not only reads user input from the `cin` object, but it can also read data from a file. Assuming `inFile` is a file stream object, the following statement shows the `>>` operator reading data from the file into the variable `name`:

```
inFile >> name;
```

In Program 3-29, the file demofile.txt was created and the following list of names was stored there.

![](bbox=[0.085, 0.385, 0.185, 0.505])

+   - Bach
+   - Beethoven
+   - Mozart
+   - Schubert

Program 3-30 demonstrates the use of the `>>` operator to read the names from the file and store them in a variable.

# Program 3-30

```
1 // This program reads data from a file.
2 #include <iostream>
3 #include <fstream>
4 using namespace std;
5
6 int main()
7 {
8    ifstream inFile;
9    const int SIZE = 81;
10   char name[SIZE];
11
12   inFile.open("demofile.txt");
13   cout << "Reading data from the file.\n";
14
15   inFile >> name;     // Read name 1 from the file
16   cout << name << endl; // Display name 1
17
(program continues)
```