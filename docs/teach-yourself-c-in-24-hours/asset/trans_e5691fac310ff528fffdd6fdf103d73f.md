

静态成员变量 howManyCats 在 Cat 声明的第 11 行和第 13 行被声明为私有访问。公共访问器 getHowMany() 在第 10 行被声明为公共和静态。

因为 getHowMany() 是公共的，所以任何函数都可以访问它。因为它是静态的，不需要拥有 Cat 类型的对象来调用它。因此，在第 41 行，函数 countCats() 能够访问公共静态访问器，即使它无法访问 Cat 对象。当然，你也可以在 main() 中对任何可用的 Cat 对象调用 getHowMany()，就像其他任何访问器函数一样。

> 静态成员函数没有 this 指针，因此不能声明为 const。此外，因为成员数据变量在成员函数中通过 this 指针访问，静态成员函数不能访问任何非静态成员变量。

## 类的包含

如前面所见，类的成员数据可以包含另一个类的对象。C++ 程序员说外部类包含内部类。Employee 类可能包含用于员工姓名的 String 对象，以及用于员工薪水等的整数。

清单 20.3 中的 String 类定义了一个精简但有用的类。该文件应保存为 String.hpp，并在本节后面的另一个程序中使用。

## 清单 20.3 String.hpp 的完整文本。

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

此清单中没有 main() 函数，因此无法作为程序运行。

你已将清单 20.3 中的代码保存在名为 String.hpp 的文件中。每当需要 String 类时，都可以使用 #include 预处理指令包含此代码。例如，在清单 20.4 的开头，会出现 #include "string.hpp"。这会将 String 类添加到你的程序中。

请注意，清单 20.3 中有许多语句被注释掉了；它们用于练习。在第 22 行，静态成员变量 constructorCount 被声明，在第 154 行它被初始化。该变量在每个 String 构造函数中递增。

Employee 程序（清单 20.4）包含一个 Employee 类，该类使用三个 String 对象。

## 清单 20.4 Employee.cpp 的完整文本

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

将显示以下输出：

```
Name: Edythe Levine
Address: 14461 Shore Parkway
Salary: 50000
```

清单 20.4 显示了 Employee 类，该类包含三个 String 对象：firstname、lastName 和 address。

在第 70 行，创建了一个 Employee 对象并传入四个值来初始化它。

在第 71 行，调用了 Employee 访问函数 setSalary()，并传入字面量 50000。

在第 72 行，使用 C++ 字符串常量创建并初始化了一个字符串。然后将此字符串对象作为参数传递给第 73 行的 setLastName()。

在第 74 行，使用另一个字符串常量调用了 Employee 函数 setFirstName()。Employee 没有以字符串作为参数的 setFirstName() 函数；setFirstName() 需要一个常量字符串引用。

编译器可以解决这个问题，因为它知道如何从常量字符串创建 String 对象。它之所以知道，是因为你在清单 20.3 的第 9 行告诉了它如何做到这一点。

## 访问包含类的成员

Employee 对象无法特殊访问 String 的成员变量。如果 Employee 对象 edie 尝试访问其自身 firstName 成员变量的成员变量 len，将会出现编译时错误。不过，这并不是什么负担。访问器函数为 String 类提供了接口。Employee 类无需担心实现细节，就像它不担心整数变量 salary 如何存储其信息一样。

## 过滤对包含成员的访问

请注意，String 类提供了 operator+。Employee 类的设计者通过声明，阻止了在 Employee 对象上调用 operator+ 的访问权限。

