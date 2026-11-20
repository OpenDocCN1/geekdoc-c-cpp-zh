

将 FOOTBALL 存储在 popularSport 中。该语句：

```
mySport = popularSport;
```

将 popularSport 的值复制到 mySport 中。

## 枚举类型上的操作

枚举类型不允许进行算术运算。因此，以下语句是非法的：

```
mySport = popularSport + 2;        //illegal
popularSport = FOOTBALL + SOCCER;  //illegal
popularSport = popularSport * 2;   //illegal
```

此外，枚举类型不允许进行递增和递减操作。因此，以下语句是非法的：

```
popularSport++; //illegal
popularSport--; //illegal
```

假设你想将 popularSport 的值增加 1。你可以按如下方式使用强制类型转换运算符：

```
popularSport = static_cast<sports>(popularSport + 1);
```

当使用类型名时，编译器假设用户知道自己在做什么。因此，前面的语句会被编译，并在执行期间，将 popularSport 的值推进到列表中的下一个值。考虑以下语句：

```
popularSport = FOOTBALL;
popularSport = static_cast<sports>(popularSport + 1);
```

第二条语句之后，popularSport 的值为 HOCKEY。同样，以下语句：

```
popularSport = FOOTBALL;
popularSport = static_cast<sports>(popularSport - 1);
```

会导致将 BASKETBALL 存储在 popularSport 中。

## 关系运算符

因为枚举是一组有序的值，所以可以将关系运算符与枚举类型一起使用。再次假设你拥有前面定义过的枚举类型 sports 和变量 popularSport 及 mySport。那么：

```
FOOTBALL < SOCCER is true
HOCKEY > BASKETBALL is true
BASEBALL < FOOTBALL is false
```

假设：

```
popularSport = SOCCER;
mySport = VOLLEYBALL;
```

那么：

```
popularSport < mySport is true
```

## 枚举类型与循环

请回顾，枚举类型是一种整型，并且使用强制类型转换运算符（即类型名），你可以递增、递减和比较枚举类型的值。因此，你可以在循环中使用这些枚举类型。假设 mySport 是前面声明的变量。考虑以下 for 循环：

```
for (mySport = BASKETBALL; mySport <= SOCCER;
mySport = static_cast<sports>(mySport + 1))
```

这个 for 循环有五次迭代。

在循环中使用枚举类型可以提高程序的可读性。

## 枚举类型的输入/输出

因为输入和输出仅针对 int、char、double 等内置数据类型定义，所以枚举类型不能直接进行输入或输出。但是，你可以间接地对枚举进行输入和输出。示例 7-5 说明了这一概念。

## 示例 7-5

假设你有以下语句：

```
enum courses {ALGEBRA, BASIC, PASCAL, CPP, PHILOSOPHY, ANALYSIS,
CHEMISTRY, HISTORY};
courses registered;
```

第一条语句定义枚举类型 courses；第二条声明类型为 courses 的变量 registered。你可以借助 char 数据类型读取（即输入）枚举类型。请注意，你可以通过读取第一个字符来区分枚举类型 courses 中的一些值，而通过读取前两个字符来区分其他值。例如，你可以通过读取第一个字符来区分 ALGEBRA 和 BASIC；你可以通过读取前两个字符来区分 ALGEBRA 和 ANALYSIS。要从键盘读取这些值，你需要读取两个字符，然后使用选择结构将值赋给变量 registered。因此，你需要声明两个 char 类型的变量。

```
char ch1, ch2;
cin >> ch1 >> ch2; //Read two characters
```

以下 switch 语句将适当的值赋给变量 registered：

```
switch (ch1)
{
case 'a':
case 'A':
    if (ch2 == 'l' || ch2 == 'L')
        registered = ALGEBRA;
    else
        registered = ANALYSIS;
    break;
case 'b':
case 'B':
    registered = BASIC;
    break;
case 'c':
case 'C':
    if (ch2 == 'h' || ch2 == 'H')
        registered = CHEMISTRY;
    else
        registered = CPP;
    break;
case 'h':
case 'H':
    registered = HISTORY;
    break;
case 'p':
case 'P':
    if (ch2 == 'a' || ch2 == 'A')
        registered = PASCAL;
    else
        registered = PHILOSOPHY;
    break;
default:
    cout << "Illegal input." << endl;
}
```

你也可以使用 string 类型向变量 registered 输入值。例如，以下代码实现了此功能：

```
string course;
cin >> course;
if (course == "algebra")
    registered = ALGEBRA;
else if (course == "analysis")
    registered = ANALYSIS;
else if (course == "basic")
    registered = BASIC;
else if (course == "chemistry")
    registered = CHEMISTRY;
else if (course == "cpp")
    registered = CPP;
else if (course == "history")
    registered = HISTORY;
else if (course == "pascal")
    registered = PASCAL;
else if (course == "philosophy")
    registered = PHILOSOPHY;
else
    cout << "Illegal input." << endl;
```

同样，你可以间接地输出枚举类型：

```
switch (registered)
{
case ALGEBRA:
    cout << "Algebra";
    break;
case ANALYSIS:
    cout << "Analysis";
    break;
case BASIC:
    cout << "Basic";
    break;
case CHEMISTRY:
    cout << "Chemistry";
    break;
case CPP:
    cout << "CPP";
    break;
case HISTORY:
    cout << "History";
    break;
case PASCAL:
    cout << "Pascal";
    break;
case PHILOSOPHY:
    cout << "Philosophy";
}
```

**注意** 如果你尝试直接输出枚举常量的值，计算机将输出分配给该枚举常量的值。例如，假设 `registered = ALGEBRA`。以下语句将输出值 0，因为分配给 `ALGEBRA` 的（默认）值是 0：

```
cout << registered << endl;
```

同样，以下语句将输出 4：

```
cout << PHILOSOPHY << endl;
```

## 函数与枚举类型

你可以像传递任何其他简单数据类型一样，将枚举类型作为参数传递给函数——即通过值或引用传递。同样，就像任何其他简单数据类型一样，函数可以返回枚举类型的值。利用此功能，你可以使用函数对枚举类型进行输入和输出。

以下函数从键盘输入数据并返回枚举类型的值。假设枚举类型 `courses` 已如前面定义：

```
courses readCourses()
{
    courses registered;
    char ch1, ch2;

    cout << "Enter the first two letters of the course: "
         << endl;
    cin >> ch1 >> ch2;

    switch (ch1)
    {
    case 'a':
    case 'A':
        if (ch2 == 'l' || ch2 == 'L')
            registered = ALGEBRA;
        else
            registered = ANALYSIS;
        break;
    case 'b':
    case 'B':
        registered = BASIC;
        break;
    case 'c':
    case 'C':
        if (ch2 == 'h' || ch2 == 'H')
            registered = CHEMISTRY;
        else
            registered = CPP;
        break;
    case 'h':
    case 'H':
        registered = HISTORY;
        break;
    case 'p':
    case 'P':
        if (ch2 == 'a' || ch2 == 'A')
            registered = PASCAL;
        else
            registered = PHILOSOPHY;
        break;
    default:
        cout << "Illegal input." << endl;
    }
    return registered;
} //end readCourses
```

如前面所示，你也可以在函数 readCourses 中使用 string 类型来向类型为 courses 的变量输入值。详细内容留作练习。

以下函数输出枚举类型的值：

```
void printEnum(courses registered)
{
    switch (registered)
    {
    case ALGEBRA:
        cout << "Algebra";
        break;
    case ANALYSIS:
        cout << "Analysis";
        break;
    case BASIC:
        cout << "Basic";
        break;
    case CHEMISTRY:
        cout << "Chemistry";
        break;
    case CPP:
        cout << "CPP";
        break;
    case HISTORY:
        cout << "History";
        break;
    case PASCAL:
        cout << "Pascal";
        break;
    case PHILOSOPHY:
        cout << "Philosophy";
    } //end switch
} //end printEnum
```

## 定义枚举类型时声明变量

在前面的章节中，你先定义枚举类型，然后声明该类型的变量。C++ 允许你将这两个步骤合并为一个。也就是说，你可以在定义枚举类型时声明枚举类型的变量。例如，语句：

```
enum grades {A, B, C, D, F} courseGrade;
```

定义枚举类型 grades，并声明类型为 grades 的变量 courseGrade。

