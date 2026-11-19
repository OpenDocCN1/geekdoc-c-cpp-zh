```
8 // Enter a source file
9 cout << "Enter a source file name: ";
10 string inputFilename;
11 cin >> inputFilename;
12
13 // Enter a target file
14 cout << "Enter a target file name: ";
15 string outputFilename;
16 cin >> outputFilename;
17
18 // Create input and output streams
19 ifstream input(inputFilename.c_str());
20 ofstream output(outputFilename.c_str());
21
22 if (input.fail())
23 {
24 cout << "inputFilename << " does not exist" << endl;
25 cout << "Exit program" << endl;
26 return 0;
27 }
28
29 char ch = input.get();
30 while (!input.eof()) // Continue if not end of file
31 {
32 output.put(ch); // put function
33 ch = input.get(); // Read next character
34 }
35
36 input.close(); // close file
37 output.close(); // close file
38
39 cout << "\nCopy Done" << endl;
40
41 return 0;
42 }
```

![](bbox=[0.105, 0.605, 0.75, 0.665])

The program prompts the user to enter a source file name in line 11 and a target file name in line 16. An input object for `inputFilename` is created in line 19 and an output object for `outputFilename` in line 20. File names must be C-strings. `inputFilename.c_str()` returns a C-string from string `inputFilename`.

Lines 22-27 check whether the input file exists. Lines 30-34 read characters repeatedly one at a time using the `get` function and write the character to the output file using the `put` function.

Suppose lines 29-34 are replaced by the following code:

```
while (!input.eof()) // Continue if not end of file
{
    output.put(input.get());
}
```

What will happen? If you run the program with this new code, you will see that the new file is one byte larger than the original one. The new file contains an extra garbage character at the end. This is because when the last character is read from the input file using `input.get()`,