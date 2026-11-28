

## 程序 11-22（续）

```cpp
50 //***************************************************************
51 // Writes a row of the table, using the given tag for the table *
52 // data. The tag may be td for table data or th for table header. *
53 //***************************************************************
54 void HTMLTable::writeRow(ostream &out, string tag, vector<string> row)
55 {
56     out << "<tr>\n";
57     for (unsigned int k = 0; k < headers.size(); k++)
58     {
59         out << "<" << tag << "> "
60             << row[k] << " </" << tag << "> ";
61     }
62     out << "\n</tr>\n";
63 }
64
65 //***************************************************************
66 // Overloaded stream output operator << *
67 //***************************************************************
68 ostream & operator<<(ostream &out, HTMLTable htmlTable)
69 {
70     out << "<table border = \"1\">\n";
71     // Write the headers
72     htmlTable.writeRow(out, "th", htmlTable.headers);
73     // Write the rows of the table
74     for (unsigned int r = 0; r < htmlTable.rows.size(); r++)
75     {
76         htmlTable.writeRow(out, "td", htmlTable.rows[r]);
77     }
78     // Write end tag for table
79     out << "</table>\n";
80     return out;
81 }
82
83 int main()
84 {
85     // Hard-coded data for table column headers
86     // The arrays must have empty string sentinels
87     string headers [] = {"Name", "Address", "Phone", ""};
88
89     // Hard-coded data for the two rows of the table
90     // The arrays must have empty string sentinels
91     string person1 [] =
92         {"Mike Sane", "1215 Mills St", "630-728-1293", ""};
93     string person2 [] =
94         {"Natasha Upenski", "513 Briarcliff Ln", "412-672-1004", ""};
95
96     // Create the HTML table object and set its members
97     HTMLTable hTable;
98     hTable.setHeaders(StringVector(headers));
99     hTable.addRow(StringVector(person1));
100     hTable.addRow(StringVector(person2));
101
102     // Open a file and write the HTML code to the file
103     ofstream outFile("c:\\temp\\table.html");
104     outFile << hTable;
105     outFile.close();
106
107     // Write the same HTML code to the screen for ease of viewing
108     cout << hTable;
109     // Use the default browser to view generated HTML table
110     system("c:\\temp\\table.html");
111
112     return 0;
113 }
```

### 浏览器中显示的程序输出

| 姓名 | 地址 | 电话 |
|---|---|---|
| Mike Sane | 1215 Mills St | 630-555-1293 |
| Natasha Upenski | 513 Briarcliff Ln | 412-555-1004 |

## 复习问题与练习

### 填空题与简答题

- 1. 如果成员变量被声明为 ______，则该类的所有对象都共享该变量。
- 2. 静态成员变量在 ______ 类之外定义。
- 3. 一个(n) ______ 成员函数不能访问其自身类中的任何非静态成员变量。
- 4. 静态成员函数可以在 ______ 其类的任何实例被定义之前被调用。
- 5. 一个(n) ______ 函数不是类的成员，但可以访问类的私有成员。
- 6. 一个(n) ______ 告诉编译器某个特定类将在程序稍后声明。
- 7. 当对象被赋予同类另一个对象的值时，______ 是默认行为。
- 8. 一个(n) ______ 是一种特殊的构造函数，每当新对象用另一个对象的数据初始化时都会被调用。
- 9. ______ 是一种特殊的内置指针，自动作为隐藏参数传递给所有非静态成员函数。
- 10. 运算符可以被 ______ 以便与特定类一起工作。
- 11. 当 ______ 运算符被重载时，其函数必须有一个虚拟参数。
- 12. 将一个类的实例作为另一个类的成员称为 ______。
- 13. 对象组合对于在两个类之间创建 ______ 关系很有用。
- 14. 一个接受与类类型不同的单一参数的构造函数是一个 ______ 构造函数。
- 15. 类 Stuff 同时具有拷贝构造函数和重载的 = 运算符。假设 blob 和 clump 都是 Stuff 类的实例。对于每条语句，指出将调用拷贝构造函数还是重载的 = 运算符。

```cpp
Stuff blob = clump;
clump = blob;
blob.operator=(clump);
showValues(blob); // Blob is passed by value.
```

- 16. 解释使类的成员变量成为静态所需的编程步骤。
- 17. 解释使类的成员函数成为静态所需的编程步骤。
- 18. 考虑以下类声明：

```cpp
class Thing
{
   private:
      int x;
      int y;
      static int z;
   public:
      Thing()
      { x = y = z; }
      static void putThing(int a)
      { z = a; }
};
int Thing::z = 0;
```

假设包含该类声明的程序使用以下语句定义三个 Thing 对象：

```cpp
Thing one, two, three;
```

- A) x 成员有多少个独立实例？
- B) y 成员有多少个独立实例？
- C) z 成员有多少个独立实例？
- D) 每个对象的 x 和 y 成员中将存储什么值？
- E) 编写一条语句，在定义 Thing 对象之前调用 putThing 成员函数。

- 19. 描述将一个类作为另一个类的成员（对象组合）与将一个类作为另一个类的友元之间的区别。
- 20. 类的前置声明的目的是什么？

### 查找错误

- 30. 以下每个类声明都有错误。尽可能找出所有错误。

```cpp
A) class Box
{
    private:
        double width;
        double length;
        double height;
    public:
        Box(double w, l, h)
        { width = w; length = l; height = h; }
        Box(Box b) // Copy constructor
        { width = b.width;
          length = b.length;
          height = b.height; }

        ... Other member functions follow ...
};
```

```cpp
B) class Circle
{
    private:
        double diameter;
        int centerX;
        int centerY;
    public:
        Circle(double d, int x, int y)
        { diameter = d; centerX = x; centerY = y; }
        // Overloaded = operator
        void Circle=(Circle &right)
{ diameter = right.diameter;
  centerX = right.centerX;
  centerY = right.centerY; }
... Other member functions follow ...
};
```

```cpp
C) class Point
{
private:
int xCoord;
int yCoord;
public:
Point (int x, int y)
{ xCoord = x; yCoord = y; }
// Overloaded + operator
void operator+(const &Point Right)
{ xCoord += right.xCoord;
yCoord += right.yCoord;
}
... Other member functions follow ...
};
```

```cpp
D) class Box
{
private:
double width;
double length;
double height;
public:
Box(double w, l, h)
{ width = w; length = l; height = h; }
// Overloaded prefix ++ operator
void operator++()
{ ++width; ++length; }
// Overloaded postfix ++ operator
void operator++()
{width++; length++; }
... Other member functions follow ...
};
```

```cpp
E) class Yard
{
private:
double length;
public:
Yard(double l)
{ length = l; }
// double conversion function
void operator double()
{ return length; }
... Other member functions follow ...
};
```

