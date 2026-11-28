# Program 11-22

```
1 // This program demonstrates the use of classes
2 // to put tabular data on the World Wide Web.
3 #include <iostream>
4 #include <fstream>
5 #include <string>
6 #include <vector>
7 using namespace std;
8
9 // This is a convenience class used to convert
10 // an array of strings into a vector of strings.
11 // The array of strings must be (sentinel)-terminated
12 // by a string of length 0.
13
14 class StringVector : public vector<string>
15 {
16 public:
17 StringVector(string s[])
18 {
19 int k = 0;
20 while (s[k].length() != 0)
21 {
22 this->push_back(s[k]);
23 k++;
24 }
25 }
26 };
27
28 // This class allows a 2-dimensional table expressed as
29 // a vectors of vector of strings to be transformed into
30 // HTML form.
31
32 class HTMLTable
33 {
34 private:
35 vector<string> headers;
36 vector<vector<string> > rows;
37 // Helper method for writing an HTML row in a table
38 void writeRow(ostream &out, string tag, vector<string> row);
39 public:
40 // Set headers for the table columns
41 void setHeaders(const vector<string> sheaders)
42 { this->headers = headers; }
43 // Add rows to the table
44 void addRow(const vector<string>& row)
45 { rows.push_back(row); }
46 void writeTable(ostream &out, HTMLTable htmlTable);
47 friend ostream & operator<<(ostream & out, HTMLTable htmlTable);
48 };
49 };
```