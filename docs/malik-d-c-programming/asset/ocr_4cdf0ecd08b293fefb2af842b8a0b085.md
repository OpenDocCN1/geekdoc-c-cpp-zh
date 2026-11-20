```
inFile.get(ch); //Line 7
cout << "Line 8: The first byte: " << ch << endl; //Line 8
//position the reading marker six bytes to the
//right of its current position
inFile.seekg(6L, ios::cur); //Line 9
inFile.get(ch); //read the character //Line 10
cout << "Line 11: Current byte read: " << ch //Line 11
<< endl;
//position the reading marker seven bytes
//from the beginning
inFile.seekg(7L, ios::beg); //Line 12
inFile.get(ch); //read the character //Line 13
cout << "Line 14: Seventh byte from the beginning: " //Line 14
<< ch << endl;
//position the reading marker 26 bytes
//from the end
inFile.seekg(-26L, ios::end); //Line 15
inFile.get(ch); //read the character //Line 16
cout << "Line 17: Byte 26 from the end: " << ch //Line 17
<< endl;
return 0; //Line 18
}
```

# Sample Run:

+   Line 8: The first byte: 0
+   Line 11: Current byte read: 7
+   Line 14: Seventh byte from the beginning: 7
+   Line 17: Byte 26 from the end: A

The input file contains the following line of text:

```
0123456789ABCDEFGHIJKLMNOPQRSTUVWXYZ
```

The following program illustrates how the function seekg works with structs.

# EXAMPLE E-5

Suppose customerType is a struct defined as follows:

```
struct customerType
{
 char firstName[15];
 char lastName[15];
 int ID;
 double balance;
};
```