```
Contents of P11-6.cpp
1 // This program demonstrates overloading of
2 // the assignment operator.
3 #include <iostream>
4 #include <cstdlib>
5 using namespace std;
6
7 class Simple
8 {
9 private:
10 int x;
11 public:
12 Simple(int val = 0)
13 { x = val; }
14 void setX(int val)
15 { x = val; }
16 int getX() const
17 { return x; }
18 Simple & operator = (const Simple &);
19 };
20
21 //**********************************************************
22 // Overload the = operator.
23 //**********************************************************
24 Simple & Simple::operator = (const Simple & right)
25 {
26 x = right.x;
27 return *this;
28 }
29
30 int main()
31 {
32 Simple first(10), second(20);
33
34 // Display the values of the two objects.
35 cout << "first object's data is "
36 << first.getX() << endl;
37 cout << "second object's data is "
38 << second.getX() << endl << endl;
39
40 // Call the overloaded operator.
41 cout << "Now we will assign the second object "
42 << "to the first." << endl;
43 first = second;
44
45 // Display the values of the two objects,
46 // again.
47 cout << "first object's data is "
48 << first.getX() << endl;
49 cout << "second object's data is "
50 << second.getX() << endl;
51
52 system("PAUSE");
53 return 0;
54 }
```

| Program Output |
|---|
| first object's data is 10 |
| second object's data is 20 |
| Now we will assign the second object |
| to the first. |
| first object's data is 20 |
| second object's data is 20 |

# The = Operator's Return Value

There is only one problem with the overloaded =
operator shown in Program 11-6: It has a void
return type. C++'s built-in assignment operator
allows multiple assignment statements such as
a = b = c;