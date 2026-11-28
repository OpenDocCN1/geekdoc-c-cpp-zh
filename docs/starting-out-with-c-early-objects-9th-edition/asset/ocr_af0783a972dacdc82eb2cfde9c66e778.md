# Program 11-26 (continued)

```
vector<string> person1
{ "Mike Sane", "1215 Mills St.", "630-728-1293" };
vector<string> person2
{ "Natasha Upenski", "513 Briarcliff Ln.", "412-672-1004" };
// Create the HTML table object and set its members
HTMLTable hTable;
hTable.setHeaders(headers);
hTable.addRow(person1);
hTable.addRow(person2);
// Open a file and write the HTML code to the file
ofstream outFile("c:\\temp\\table.html");
outFile << hTable;
outFile.close();
// Write the same HTML code to the screen for ease of viewing
cout << hTable;
// Use the default browser to view generated HTML table
system("c:\\temp\\table.html");
return 0;
}
```

# Program Output as Displayed in Browser

| Name | Address | Phone |
|---|---|---|
| Mike Sane | 1215 Mills St | 630-555-1293 |
| Natasha Upenski | 513 Briarcliff Ln | 412-555-1004 |

# Review Questions and Exercises

# Fill-in-the-Blank and Short Answer

+   1. If a member variable is declared ______, all objects of that class share that variable.
+   2. Static member variables are defined ______ the class.
+   3. A(n) ______ member function cannot access any nonstatic member variables in its own class.
+   4. A static member function may be called ______ any instances of its class are defined.