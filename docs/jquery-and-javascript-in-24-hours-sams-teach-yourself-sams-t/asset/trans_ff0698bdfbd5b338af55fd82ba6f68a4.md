
还剩下 3 个机器人！
删除 2 岁的那个
还剩下 2 个机器人！
删除 3 岁的那个
还剩下 1 个机器人！
删除 4 岁的那个

在第 3-14 行，声明了简化的 Robot 类。在第 10 行，howManyRobots 被声明为类型为 int 的静态成员变量。

howManyRobots 的声明并不定义一个整数；没有分配存储空间。与非静态成员变量不同，实例化 Robot 对象不会为静态成员分配存储空间，因为 howManyRobots 成员变量不在对象中。因此，在第 16 行对该变量进行定义和初始化。

忘记定义类的静态成员变量是一个常见错误。你不需要为第 13 行的 age 做这个，因为它是非静态成员变量，每次创建 Robot 对象时都会定义它，这里在第 24 行完成。

Robot 的构造函数在第 6 行递增静态成员变量。析构函数在第 7 行递减它。因此，在任何时刻，howManyRobots 都能准确统计已创建但尚未销毁的 Robot 对象数量。

从第 18 行开始的 main 函数实例化五个 Robot 对象并将它们放入数组。这调用了五个 Robot 构造函数；因此 howManyRobots 从 0 递增到 5。

程序随后遍历数组中的每个位置，在删除当前 Robot 指针之前显示 howManyRobots 的值。输出反映了起始值为 5（毕竟构造了五个），并且每次运行循环时，剩余的 Robot 就少一个。

请注意，howManyRobots 是公共的，并由 main() 直接访问。最好将其与其他成员变量一起设为私有，并提供一个公共访问器，只要你始终通过 Robot 的实例来访问数据。如果你希望在不一定有 Robot 对象可用的情况下直接访问此数据，你有两个选择：保持其公共或提供一个静态成员函数。

## 静态成员函数

静态成员函数类似于静态成员变量：它们不存在于对象中，而是存在于类的作用域中。因此，可以在没有该类对象的情况下调用它们，如清单 20.2 所示。

### 清单 20.2 StaticFunction.cpp 的完整文本

```
1: #include <iostream>
2:
3: class Robot
4: {
5: public:
6:     Robot(int newAge = 1):age(newAge) { howManyRobots++; }
7:     virtual ~Robot() { howManyRobots--; }
8:     virtual int getAge() { return age; }
9:     virtual void setAge(int newAge) { age = newAge; }
10:     static int getHowMany() { return howManyRobots; }
11: private:
12:     int age;
13:     static int howManyRobots;
14: };
15:
16: int Robot::howManyRobots = 0;
17:
18: void countRobots();
19:
20: int main()
21: {
22:     const int maxRobots = 5;
23:     Robot *gestalt[maxRobots];
24:     int i;
25:     for (i = 0; i < maxRobots; i++)
26:     {
27:         gestalt[i] = new Robot(i);
28:         countRobots();
29:     }
30:
31:     for (i = 0; i < maxRobots; i++)
32:     {
33:         delete gestalt[i];
34:         countRobots();
35:     }
36:     return 0;
37: }
38:
39: void countRobots()
40: {
41:     std::cout << "There are " << Robot::getHowMany()
42:         << " robots.\n";
43: }
```

StaticFunction 程序创建五个机器人，每次调用 `countRobots()` 静态函数来查看存在多少个机器人，如输出所示：

```
There are 1 robots.
There are 2 robots.
There are 3 robots.
There are 4 robots.
There are 5 robots.
There are 4 robots.
There are 3 robots.
There are 2 robots.
There are 1 robots.
There are 0 robots.
```

静态成员变量 `howManyRobots` 在 `Robot` 声明的第 13 行被声明为私有访问。公共访问器 `getHowMany()` 在第 10 行被声明为公共和静态。

因为 `getHowMany()` 是公共的，所以任何函数都可以访问它。因为它是静态的，不需要有一个 `Robot` 类型的对象来调用它。因此，在第 41 行，函数 `countRobots()` 能够访问公共静态访问器，尽管它无法访问 `Robot` 对象。当然，你可以在 `main()` 中对任何可用的 `Robot` 对象调用 `getHowMany()`，就像其他访问器函数一样。

> 注意
> 静态成员函数没有 `this` 指针，因此不能声明为 `const`。另外，因为成员数据变量在成员函数中使用 `this` 指针访问，静态成员函数不能访问任何非静态成员变量。

## 类的包含

如前所述，类的成员数据可以包含另一个类的对象。这在封装类（外部类）和用作其成员数据的类（内部类）之间建立了一种“包含”关系。C++ 程序员说外部类包含内部类。`Employee` 类可能包含用于员工姓名的 `String` 对象以及用于员工薪水的整数等等。

清单 20.3 中的 `String` 类定义了一个精简但有用的类。该文件应保存为 `String.hpp`，并在本节后面的另一个程序中使用。

### 清单 20.3 String.hpp 的完整文本

```
1: #include <iostream>
2: #include <string.h>
3:
4: class String
5: {
6: public:
7:     // constructors
8:     String();
9:     String(const char *const);
10:    String(const String &);
11:    ~String();
12:
13:    // overloaded operators
14:    char& operator[](int offset);
15:    char operator[](int offset) const;
16:    String operator+(const String&);
17:    void operator+=(const String&);
18:    String& operator= (const String &);
19:
20:    // general accessors
21:    int getLen() const { return len; }
22:    const char* getString() const { return value; }
23:    // static int constructorCount;
24:
25: private:
26:    String(int); // private constructor
27:    char * value;
28:    int len;
29: };
30:
31: // default constructor creates string of 0 bytes
32: String::String()
33: {
34:    value = new char[1];
35:    value[0] = '\0';
36:    len = 0;
37:    // std::cout << "\tDefault string constructor\n";
38:    // constructorCount++;
39: }
40:
41: // private (helper) constructor, used only by
42: // class functions for creating a new string of
43: // required size. Null filled.
44: String::String(int len)
45: {
46:    value = new char[len + 1];
47:    int i;
48:     for (i = 0; i < len; i++)
49:         value[i] = '\0';
50:     len = len;
51:     // std::cout << "\tString(int) constructor\n";
52:     // constructorCount++;
53: }
54:
55: String::String(const char* const cString)
56: {
57:     len = strlen(cString);
58:     value = new char[len + 1];
59:     int i;
60:     for (i = 0; i < len; i++)
61:         value[i] = cString[i];
62:     value[len] = '\0';
63:     // std::cout << "\tString(char*) constructor\n";
64:     // constructorCount++;
65: }
66:
67: String::String(const String& rhs)
68: {
69:     len = rhs.getLen();
70:     value = new char[len + 1];
71:     int i;
72:     for (i = 0; i < len; i++)
73:         value[i] = rhs[i];
74:     value[len] = '\0';
75:     // std::cout << "\tString(String&) constructor\n";
76:     // constructorCount++;
77: }
78:
79: String::~String()
80: {
81:     delete [] value;
82:     len = 0;
83:     // std::cout << "\tString destructor\n";
84: }
85:
86: // operator equals, frees existing memory
87: // then copies string and size
88: String& String::operator=(const String& rhs)
89: {
90:     if (this == &rhs)
91:         return *this;
92:     delete [] value;
93:     len = rhs.getLen();
94:     value = new char[len + 1];
95:     int i;
96:     for (i = 0; i < len; i++)
97:         value[i] = rhs[i];
98:     value[len] = '\0';
99:     return *this;
100:    // std::cout << "\tString operator=\n";
101: }
102:
103:    // non-constant offset operator, returns
104:    // reference to character so it can be
105:    // changed!
106:    char& String::operator[] (int offset)
107:    {
108:        if (offset > len)
109:            return value[len - 1];
110:        else
111:            return value[offset];
112:    }
113:
114:    // constant offset operator for use
115:    // on const objects (see copy constructor!)
116:    char String::operator[] (int offset) const
117:    {
118:        if (offset > len)
119:            return value[len-1];
120:        else
121:            return value[offset];
122:    }
123:
124:    // creates a new string by adding current
125:    // string to rhs
126:    String String::operator+(const String& rhs)
127:    {
128:        int totalLen = len + rhs.getLen();
129:        int i, j;
130:        String temp(totalLen);
131:        for (i = 0; i < len; i++)
132:            temp[i] = value[i];
133:        for (j = 0; j < rhs.getLen(); j++, i++)
134:            temp[i] = rhs[j];
135:        temp[totalLen] = '\0';
136:        return temp;
137:    }
138:
139:    // changes current string, returns nothing
140:    void String::operator+=(const String& rhs)
141:    {
142:        int rhsLen = rhs.getLen();
143:        int totalLen = len + rhsLen;
```
