# Program 13-10

```
1 // Program shows how to rewind a file. It writes a
2 // text file and opens it for reading, then rewinds
3 // it to the beginning and reads it again.
4
5 #include <iostream>
6 #include <fstream>
7 using namespace std;
8
9 int main()
10 {
11 // Variables needed to read or write file one
12 // character at a time
13 char ch;
14 fstream ioFile("rewind.txt", ios::out);
15
16 // Open file
17 if (!ioFile)
18 {
19 cout << "Error in trying to create file";
20 return 0;
21 }
22
23 // Write to file and close
24 ioFile << "All good dogs " << endl
25 << "growl, bark, and eat." << endl;
26 ioFile.close();
27
28 // Open the file
29 if (ioFile.open("rewind.txt", ios::in));
30 if (!ioFile)
31 {
32 cout << "Error in trying to open file";
33 return 0;
34 }
35
36 // Read the file and echo to screen
37 ioFile.get(ch);
38 while (!ioFile.fail())
39 {
40 cout.put(ch);
41 ioFile.get(ch);
42 }
43
44 // Rewind file
45 ioFile.clear();
46 ioFile.seekg(0, ios::beg);
47
48 // Read file again and echo to screen
49 ioFile.get(ch);
50 while (!ioFile.fail())
51 {
52 cout.put(ch);
53 ioFile.get(ch);
54 }
```