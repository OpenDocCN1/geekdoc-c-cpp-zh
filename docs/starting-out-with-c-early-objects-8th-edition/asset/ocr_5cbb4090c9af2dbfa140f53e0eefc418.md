```
13
14 //***********************************************************
15 // Copy constructor. *
16 //***********************************************************
17 MyString::MyString(const MyString &right)
18 {
19     str = new char[right.len + 1];
20     strcpy(str, right.str);
21     len = right.len;
22 }
23
24 //***********************************************************
25 // Overloaded = operator. *
26 //***********************************************************
27 MyString MyString::operator=(MyString right)
28 {
29     if (len != 0) delete [] str;
30     str = new char[right.len + 1];
31     strcpy(str, right.str);
32     len = right.len;
33     return *this;
34 }
35
36 //***********************************************************
37 // Overloaded += operator. *
38 // Concatenates the str member of right to the *
39 // str member of the calling object. *
40 // Returns the calling object. *
41 //***********************************************************
42 MyString MyString::operator+=(MyString right)
43 {
44     char *temp = str;
45     str = new char[len + right.len + 1];
46     strcpy(str, temp);
47     strcat(str, right.str);
48     if (len != 0) delete [] temp;
49     len += right.len;
50     return *this;
51 }
52
53 //***********************************************************
54 // Overloaded == operator. *
55 //***********************************************************
56 bool operator==(MyString left, MyString right)
57 {
58     return strcmp(left.str, right.str) == 0;
59 }
60
61 //***********************************************************
62 // Overloaded != operator. *
63 //***********************************************************
64 bool operator!=(MyString left, MyString right)
65 {
66     return strcmp(left.str, right.str) != 0;
67 }
```