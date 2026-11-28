
The static member variable howManyCats is declared to have private access on lines 11 and 13 of the Cat declaration. The public accessor getHowMany() is declared to be both public and static on line 10.

Because getHowMany() is public, it can be accessed by any function. Because it is static, there is no need to have an object of type Cat on which to call it. Therefore, on line 41, the function countCats() is able to access the public static accessor even though it has no access to a Cat object. Of course, you could have called getHowMany() on any Cat objects available in main(), as with any other accessor function.

> Static member functions do not have a this pointer, so they cannot be declared const. Also, because member data variables are accessed in member functions using the this pointer, static member functions cannot access any nonstatic member variables.

## Containment of Classes

As you have seen previously, it is possible for the member data of a class to include objects of another class. C++ programmers say that the outer class contains the inner class. An Employee class might contain String objects for the name of the employee as well as integers for the employee's salary and so forth.

The String class in Listing 20.3 defines a stripped-down but useful class. The file should be saved as String.hpp and is used in another program later in this section.

## LISTING 20.3 The Full Text of String.hpp.

```cpp
1: #include <iostream>
2: #include <string.h>
3:
4: class String
5: {
6: public:
7:   // constructors
8:   String();
9:   String(const char *const);
10: String(const String &);
11: ~String();
12:
13:   // overloaded operators
14: char& operator[](int offset);
15: char operator[](int offset) const;
16: String operator+=(const String&);
17: void operator=(const String&);
18: String& operator= (const String &);
19:
20:   // general accessors
21: int getLen() const { return len; }
22: const char* getString() const { return value; }
23: // static int constructorCount;
24:
25: private:
26: String(int); // private constructor
27: char* value;
28: int len;
29: };
30:
31: // default constructor creates string of 0 bytes
32: String::String()
33: {
34: value = new char[1];
35: value[0] = '\0';
36: len = 0;
37: // std::cout << "\tDefault string constructor\n";
38: // constructorCount++;
39: }
40:
41: // private (helper) constructor, used only by
42: // class functions for creating a new string of
43: // required size. Null filled.
44: String::String(int len)
45: {
46: value = new char[len + 1];
47: int i;
48: for (i = 0; i < len; i++)
49: value[i] = '\0';
50: len = len;
51: // std::cout << "\tString(int) constructor\n";
52: // constructorCount++;
53: }
54:
55: String::String(const char* const cString)
56: {
57: len = strlen(cString);
58: value = new char[len + 1];
59: for (i = 0; i < len; i++)
60: value[i] = cString[i];
61: value[len] = '\0';
62: // std::cout << "\tString(char*) constructor\n";
63: // constructorCount++;
64: }
65:
66: String::String(const String& rhs)
67: {
68: len = rhs.getLen();
69: value = new char[len + 1];
70: int i;
71: for (i = 0; i < len; i++)
72: value[i] = rhs[i];
73: value[len] = '\0';
74: // std::cout << "\tString(String&) constructor\n";
75: // constructorCount++;
76: }
77:
78: String::~String()
79: {
80: delete [] value;
81: len = 0;
82: // std::cout << "\tString destructor\n";
83: }
84:
85: // operator equals, frees existing memory
86: // then copies string and size
87: String& String::operator=(const String& rhs)
88: {
89: if (this == &rhs)
90: return *this;
91: delete [] value;
92: value = new char[len + 1];
93: int i;
94: for (i = 0; i < len; i++)
95: value[i] = rhs[i];
96: value[len] = '\0';
97: return *this;
98: // std::cout << "\tString operator=\n";
99: }
100:
101: // non constant offset operator, returns
102: // reference to character so it can be
103: // changed!
104: char& String::operator[](int offset)
105: {
106: if (offset > len)
107: return value[len - 1];
108: else
109: return value[offset];
110: }
111:
112: // constant offset operator for use
113: // on const objects (see copy constructor!)
114: char String::operator[](int offset) const
115: {
116: if (offset > len)
117: return value[len-1];
118: else
119: return value[offset];
120: }
121:
122: // creates a new string by adding current
123: // string to rhs
124: String String::operator+(const String& rhs)
125: {
126: int totalLen = len + rhs.getLen();
127: int i, j;
128: String temp(totalLen);
129: for (i = 0; i < len; i++)
130: temp[i] = value[i];
131: for (j = 0; j < rhs.getLen(); j++, i++)
132: temp[i] = rhs[j];
133: temp[totalLen] = '\0';
134: return temp;
135: }
136:
138: // changes current string, returns nothing
139: void String::operator+=(const String& rhs)
140: {
141:   int rhsLen = rhs.getLen();
142:   int totalLen = len + rhsLen;
143:   int i, j;
144:   String temp(totalLen);
145:   for (i = 0; i < len; i++)
146:     temp[i] = value[i];
147:   for (j = 0; j < rhs.getLen(); j++, i++)
148:     temp[i] = rhs[i];
149:   temp[totalLen] = '\0';
150:   *this = temp;
151: }
152:
153: // int String::constructorCount = 0;
```

There's no main() function in this listing, so it can't be run as a program.

You have the code from Listing 20.3 in a file called String.hpp. Any time you need the String class, you can include this code with an #include preprocessor directive. For example, at the top of Listing 20.4, #include "string.hpp" appears. This adds the String class to your program.

Note that a number of statements in Listing 20.3 are commented out; they are used in the exercises. On line 22, the static member variable constructorCount is declared, and on line 154 it is initialized. This variable is incremented in each String constructor.

The Employee program (Listing 20.4) contains an Employee class that makes use of three String objects.

## LISTING 20.4 The Full Text of Employee.cpp

```cpp
1: #include "String.hpp"
2:
3: class Employee
4: {
5:   public:
6:     Employee();
7:     Employee(char *, char *, char *, long);
8:     ~Employee();
9:     Employee(const Employee&);
10:    Employee& operator=(const Employee&);
11:
12:    const String& getFirstName() const { return firstName; }
13:    const String& getLastName() const { return lastName; }
14:    const String& getAddress() const { return address; }
15:    long getSalary() const { return salary; }
16:
17:    void setFirstName(const String& fName)
18:      { firstName = fName; }
19: void setLastName(const String& lName)
20: { lastName = lName; }
21: void setAddress(const String& newAddress)
22: { address = newAddress; }
23: void setSalary(long newSalary) { salary = newSalary; }
24: private:
25: String firstName;
26: String lastName;
27: String address;
28: long salary;
29: };
30:
31: Employee::Employee():
32: firstName(""),
33: lastName(""),
34: address(""),
35: salary(0)
36: {}
37:
38: Employee::Employee(char* newFirstName, char* newLastName,
39: char* newAddress, long newSalary):
40: firstName(newFirstName),
41: lastName(newLastName),
42: address(newAddress),
43: salary(newSalary)
44: {}
45:
46: Employee::Employee(const Employee& rhs):
47: firstName(rhs.getFirstName()),
48: lastName(rhs.getLastName()),
49: address(rhs.getAddress()),
50: salary(rhs.getSalary())
51: {}
52:
53: Employee::~Employee() {}
54:
55: Employee& Employee::operator=(const Employee& rhs)
56: {
57: if (this == &rhs)
58: return *this;
59:
60: firstName = rhs.getFirstName();
61: lastName = rhs.getLastName();
62: address = rhs.getAddress();
63: salary = rhs.getSalary();
64:
65: return *this;
66: }
67:
68: int main()
69: {
70: Employee edie("Jane", "Doe", "1461 Shore Parkway", 20000);
71: edie.setSalary(50000);
72: String lastName("Levine");
73: edie.setLastName(lastName);
74: edie.setFirstName("Edythe");
75:
76:    std::cout << " Name: ";
77:    std::cout << edie.getFirstName().getString();
78:    std::cout << " " << edie.getLastName().getString();
79:    std::cout << "\nAddress: ";
80:    std::cout << edie.getAddress().getString();
81:    std::cout << " \nSalary: ";
82:    std::cout << edie.getSalary() << "\n";
83:
84:   return 0;
```

The following output is displayed:

```
Name: Edythe Levine
Address: 14461 Shore Parkway
Salary: 50000
```

Listing 20.4 shows the Employee class, which contains three String objects: firstname, lastName, and address.

On line 70, an Employee object is created and four values are passed in to initialize it.

On line 71, the Employee access function setSalary() is called, with the literal 50000.

On line 72, a string is created and initialized using a C++ string constant. This string object is then used as an argument to setLastName() on line 73.

On line 74, the Employee function setFirstName() is called with another string constant. Employee does not have a function setFirstName() that takes a character string as its argument; setFirstName() requires a constant string reference.

The compiler resolves this because it knows how to make a String object from a constant character string. It knows this because you told it how to do so on line 9 of Listing 20.3.

## Accessing Members of the Contained Class

Employee objects do not have special access to the member variables of String. If the Employee object edie tries to access the member variable len of its own firstName member variable, it gets a compile-time error. This is not much of a burden, however. The accessor functions provide an interface for the String class. The Employee class need not worry about the implementation details any more than it worries about how the integer variable, salary, stores its information.

## Filtering Access to Contained Members

Note that the String class provides operator+. The designer of the Employee class has blocked access to operator+ being called on Employee objects by declaring that
