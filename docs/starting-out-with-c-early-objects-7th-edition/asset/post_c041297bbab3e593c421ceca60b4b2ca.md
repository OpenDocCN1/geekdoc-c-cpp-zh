
```cpp
// set headers for the table columns
void setHeaders(const vector<string>& headers)
{ this->headers = headers; }
}
// this->headers = headers;
// void addRow(const vector<string>& row)
// {
// Write the table into HTML form onto an output stream
friend ostream& operator<<(ostream& out, HTMLTable& table)
{
}
// Writes a row of the table, using the given tag for the table
// data. The tag may be td for table data or th for table header.
void writeRow(ostream& out, const vector<string>& row, const string& tag)
{
out << "<tr>";
for (unsigned int i = 0; i < row.size(); ++i)
{
out << "<" << tag << ">" << row[i] << "</" << tag << ">";
}
out << "</tr>\n";
}
// Overloaded stream output operator <<
ostream& operator<<(ostream& out, HTMLTable& table)
{
out << "<table border=\"1\">\n";
// Write the headers.
if (!table.headers.empty())
{
// Write the row of the table
for (unsigned int i = 0; i < table.headers.size(); ++i)
{
writeRow(out, "<th>", table.headers[i]);
}
}
// Write end tag for table
out << "</table>\n";
return out;
}
```

```cpp
11 }
12 set_name()
13 {
14 // Hard-coded data for table column headers
15 string headers [] = {"Name", "Address", "Phone"};
16
17 // Hard-coded data for table row entries
18 string names [] = {"Mike", "Natasha"};
19 string addresses [] = {"1215 Mills St.", "513 Briarcliff Ln."};
20 string phones [] = {"630-555-1293", "412-555-1004"};
21
22 // Hard-coded data for the two rows of the table
23 string row1 [] = {"Mike Same", "1215 Mills St.", "630-555-1293"};
24 string row2 [] = {"Natasha Upside", "513 Briarcliff Ln.", "412-555-1004"};
25
26 // Create the HTML table object and set its members
27 Mobile.addRow(headers);
28 Mobile.addRow(row1);
29 Mobile.addRow(row2);
30
31 // Open a file and write the HTML code to the file
32 ofstream output_file;
33 output_file.open("table.html");
34
35 // Write the same HTML code to the screen for ease of viewing
36 cout << "The default browser will view generated HTML table";
37 system("start table.html");
38
39 return 0;
40 }
```

| Name | Address | Phone |
|---|---|---|
| Mike Same | 1215 Mills St. | 630-555-1293 |
| Natasha Upside | 513 Briarcliff Ln. | 412-555-1004 |

## Review Questions and Exercises

### Fill-in-the-Blank and Short Answer

- 1. If a member variable is declared that variable, all objects of that class share
- 2. Static member variables are defined the class.

- 3. A(n) __________ member function cannot access any nonstatic member variables in its own class.
- 4. A static member function may be called __________ any instances of its class are defined.
- 5. A(n) __________ function is not a member of a class, but has access to the private members of the class.
- 6. A(n) __________ tells the compiler that a specific class will be declared later in the program.
- 7. __________ is the default behavior when an object is assigned the value of another object of the same class.
- 8. A(n) __________ is a special constructor, called whenever a new object is initialized with another object of the same class.
- 9. __________ is a special built-in pointer that is automatically passed as a hidden argument to all nonstatic member functions.
- 10. An operator may be __________ to work with a specific class.
- 11. When the __________ operator is overloaded, its function must have a dummy parameter.
- 12. Making an instance of one class a member of another class is called __________.
- 13. Object composition is useful for creating a(n) __________ relationship between two classes.
- 14. A constructor that takes a single parameter of a type different from the class type is a __________ constructor.
- 15. The class __________ has both a copy constructor and an overloaded = operator.

Assume that blah and clop are both instances of the same class. For each of the statements, indicate whether the copy constructor or the overloaded = operator will be called.

```cpp
stuff blah = clop;
clop = blah;
blah.operator=(clop); // blah is passed by value.
overloaded(blah);
```

- 16. Explain the programming steps necessary to make a class's member variable static.

- 17. Explain the programming steps necessary to make a class's member function static.

18. Consider the following class declaration:

```cpp
class thing
{
    private:
        int x;
        static int x;
        static int y;
    public:
        thing();
        static void print_xy(thing &a)
        { x = y; }
        { a.x = a.y; }
};
int thing::x = 0;
```

Assume a program containing the class declaration defines three thing objects with the following statement:

```cpp
thing one, two, three;
```

- A) How many separate instances of the x member exist?
- B) How many separate instances of the y member exist?
- C) How many separate instances of the z member exist?

- D) What value will be stored in the x and y members of each object?

- E) Write a statement that will call the printing member function before the flying objects are defined.

19. Describe the difference between making a class a member of another class (object composition) and making a class a friend of another class.

20. What is the purpose of a forward declaration of a class?

21. Explain why memberwise assignment can cause problems with a class that contains a pointer member.

22. Explain why a class's copy constructor is called when an object of that class is passed by value into a function.

23. Explain why the parameter of a copy constructor must be a reference.

24. Assume a class named Bird exists. Write the header for a member function that overloads the - operator for that class.

25. Assume a class named Dollar exists. Write the headers for member functions that overload the prefix and postfix ++ operators for that class.

26. Assume a class named Ym exists. Write the header for a member function that overloads the < operator for that class.

27. Assume a class named Length exists. Write the header for a member function that overloads the stream insertion << operator for that class.

28. Assume a class named Collection exists.
Write the header for a member function that
overloads the [] operator for that class.

29. Explain why a programmer would want
to overload operators rather than use regular
member functions to perform similar
operations.

## Find the Error.

30. Each of the following class declarations
has errors. Locate as many as you can.

```cpp
A) class Box
{
private:
    double width;
    double length;
    double height;
public:
    Box(double w, double l, double h)
    { width = w; length = l; height = h; }
    // Member functions for
    // width, length, height go here
    double getWidth() const;
    double getLength() const;
    double getHeight() const;
    // Other member functions follow . . .
};
```

```cpp
B) class Circle
{
private:
    double diameter;
    int xCenter;
    int yCenter;
public:
    Circle(double d, int x, int y)
    { diameter = d; xCenter = x; yCenter = y; }
    // Overloaded operator
    void Circle::operator = (const Circle &right)
    {
    diameter = right.diameter;
    xCenter = right.xCenter;
    yCenter = right.yCenter;
    }
    // Other member functions follow . . .
};
```

```cpp
C) class Point {
   private:
       int xcoord;
       int ycoord;
   public:
       Point ( int x = 0, int y = 0 )
       /* Construct a point with xcoord = x,
          ycoord = y */
       void setcoord ( int newx, int newy )
       { xcoord = newx; ycoord = newy;
         xcoord = right.xcoord;
         ycoord = right.ycoord; }
   };
   ... Other member functions follow ...
```

```cpp
D) class box {
   private:
       double width;
       double length;
       double height;
   public:
       Box(double w = 1, double length = 1, double height = 1)
       // Overloaded prefix ++ operator
       void operator++()
       { width++; length++; height++; }
       // Overloaded postfix ++ operator
       void operator++(int)
       { width++; length++; height++; }
   };
   ... Other member functions follow ...
```

```cpp
E) class bank {
   private:
       double balance;
   public:
       Transaction( double l, double j )
       { balance = l + j; }
       // double conversion function
       operator double()
       { return balance; }
   };
   ... Other member functions follow ...
```

Fill-in-the-Blank

31. A derived class inherits the ____________________
of its base class.

32. The base class named in the following
