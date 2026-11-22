

- 4. 调用 `precision()` 函数设置精度，然后显示说明，并在循环中第二次显示数组值。

```cpp
cout.precision(2);
cout << "After precision(2) call" << endl;
for(x = 0; x < ARRAY_SIZE; ++x)
{
    cout.width(FIELD_SIZE);
    cout << values[x] << endl;
}
```

- 5. 将 `fixed` 操纵符与 `cout` 对象一起使用。显示说明，然后再次显示值。精度仍保持为先前语句中设置的 2。添加返回语句和函数的右花括号。

```cpp
cout << fixed;
cout << "After fixed is added" << endl;
for(x = 0; x < ARRAY_SIZE; ++x)
{
    cout.width(FIELD_SIZE);
    cout << values[x] << endl;
}
return 0;
}
```

- 6. 将文件另存为 `DemoPrecision.cpp`。编译并运行程序。输出显示在图 13-41 中。第一次循环执行显示存储在数组中的计算值。在第二次循环中，每个数组元素都以精度 2 显示。换句话说，每行显示两个最有效数字，即 2 和 3，相对于小数点的正确位置。在第三次循环中，调用 `fixed` 操纵符后，每个值都显示小数点右侧的两个有效数字。

![](img/931ae0131a3043a96531f0f62c6ccd8c_679_0.png)

图 13-41 DemoPrecision.cpp 的输出

## 创建操纵符

在下一组步骤中，你将创建一个操纵符，用于格式化学生绩点平均分，使它们都在宽度为七个字符的字段中显示三位小数。

- 1. 在 C++ 编辑器中打开一个新文件。按如下方式键入所需的第一条语句：

```cpp
#include <iostream>
#include <iomanip>
using namespace std;
```

- 2. 创建实际执行创建格式正确的绩点平均分工作的函数。该函数将 ostream 引用作为参数，并使用它来设置精度并在七个字符的字段中显示绩点平均分。

```cpp
ostream& gpa(ostream& s)
{
 s << setprecision(3);
 s << fixed;
 s.width(7);
 return s;
}
```

- 3. 开始 main() 函数，声明一个用作数组大小的常量和一个可存储绩点平均分的数组。还声明一个用于遍历数组的整数。

```cpp
int main()
{
 const int NUM = 10;
 double gradePoints[NUM];
 int x;
}
```

- 4. 编写一个 for 循环，提示用户输入绩点平均分并将其加载到数组中。显示循环控制变量加 1 的值，使用户可以跟踪自己的进度。

```cpp
for (x = 0; x < NUM; ++x)
{
 cout << "Enter grade point average for student " <<
 (x + 1) << " : ";
 cin >> gradePoints[x];
}
```

- 5. 显示说明，然后使用另一个 for 循环显示输入的绩点平均分。在 cout 语句中，你使用 gpa 操纵符来确保每个绩点平均分都使用相同的格式显示。包括 main() 函数的返回语句和右花括号。

```cpp
cout << endl << "Grade point averages are " << endl;
for (x = 0; x < NUM; ++x)
 cout << gpa << gradePoints[x] << endl;
return 0;
}
```

- 6. 将程序另存为 **GPAManipulator.cpp**。编译并运行程序。当系统提示输入绩点平均分时，输入一些没有小数部分的值，以及一些小数点右侧位数不同的值。图 13-42 显示了一个典型的执行过程，用户输入的绩点平均分都显示为三位小数，并在其字段中右对齐。

![](img/931ae0131a3043a96531f0f62c6ccd8c_681_0.png)

图 13-42 GPAManipulator 程序的典型执行

## 向文件写入和从文件读取

在下一组步骤中，你将打开一个文件用于输出，将一些朋友的姓名写入其中，关闭它，重新打开文件用于输入，并读取和显示姓名。

- 1. 在 C++ 编辑器中打开一个新文件，并输入所需的 `include` 和 `using` 语句

```cpp
#include<iostream>
#include<fstream>
#include<string>
#include<iomanip>
using namespace std;
```

- 2. 通过声明一个字符串变量来存储朋友的姓名、一个整数来计算姓名数量以及一个常量字符指针来存储文件名，启动 `main()` 函数。你必须使用常量 `char` 指针而不是 `string`，因为这是 `ifstream` 和 `ofstream` 构造函数所需的数据类型。在输出文件构造函数中使用文件名。还要定义一个输入文件，但暂时不要打开它。

## 第十三章

```cpp
int main()
{
    string name;
    int count;
    const char * FILENAME = "MyFriends.txt";
    ofstream writingFile(FILENAME);
    ifstream readingFile;
}
```

> 与将数据文件存储在程序的默认文件夹中相比，你可能更愿意使用完整路径作为文件名，例如：
> const char * FILENAME = "c:\\temp\\MyFriends.txt";

- 3. 测试输出文件是否成功打开；如果没有，显示一条消息。程序的其余语句在 else 子句中执行，即仅在文件成功打开时执行。否则，提示用户输入朋友的姓名，并在用户未指示文件结束时，将姓名写入输出文件并提示输入新姓名。

```cpp
if(!writingFile.good())
    cout << "File could not be opened for writing" <<
     endl;
else
{
    cout << "Enter a name or end-of-file to quit ";
    while(cin >> name)
    {
        writingFile << name << endl;
        cout << "Enter a name or end-of-file to quit ";
    }
}
```

- 4. 关闭输出文件，然后将其打开用于输入。将计数设置为 0。

```cpp
writingFile.close();
readingFile.open(FILENAME);
count = 0;
```

- 5. 测试文件是否成功打开，如果没有，则发出一条消息。否则，在循环中读取姓名。每读取一条记录，就向计数变量加 1，并显示计数和姓名。在姓名列表末尾，显示最终计数。在 if 语句的右花括号之后，添加返回语句和程序的右花括号。

```cpp
if(!readingFile.good())
    cout << "File could not be opened for reading" <<
    endl;
else
{
    while(readingFile >> name)
    {
        ++count;
        cout << "Friend #" << count << " " <<
        name << endl;
    }
    cout << endl << "Total number of friends is " <<
    count << endl;
    return 0;
}
```

- 6. 将文件另存为 FriendsFile.cpp。编译并运行程序。输入任意数量的朋友姓名。典型执行如图 13-43 所示。

33 某些操作系统在程序结束时不会丢弃文件输入缓冲区中的字符。因此，如果你将 MyFriends.txt 用作程序输出文件的名称，可能无法以 myfriends.txt 查看文件内容。

![](img/931ae0131a3043a96531f0f62c6ccd8c_683_0.png)

图 13-43 FriendsFile.cpp 的典型执行

- 7. 打开诸如记事本之类的文本编辑器。在编辑器中打开 MyFriends.txt 文件，并确认姓名列表出现在输出文件中。

## 章节摘要

与你创建的其他 C++ 对象一样，cout 和 cin 是类的成员。它们使用继承和多态；它们具有其他类对象的所有特征。它们是 ostream 的类成员。在 C++ 中，流是用于输入或输出操作的字节序列。C++ 提供低级和高级输入/输出（I/O）功能。

C++ 的创建者已重载 >> 以用于输入所有内置数据类型。当你在程序文件顶部包含 iostream 时，你可以访问这些函数以及 get()、ignore()、getline() 和其他输入函数。

除了重载的插入运算符之外，ostream 类还提供其他有用的输出函数，包括 setf()、unsetf()、width() 和 precision()。

操纵符（或操纵符函数）用于操纵或更改 cout 对象的状态。当你使用操纵符时，你将插入运算符与 cout 对象一起使用。fixed 操纵符允许你输出指定数量的小数位。许多其他操纵符已被编码并放置在 C++ 编译器附带的库中；你可以使用 endl、setprecision()、setw()、setiosflags()、resetiosflags()、oct、hex 和 showbase 操纵符。

当你创建操纵符函数时，所需结果会变得更加清晰。你创建的任何输出操纵符函数都应将 ostream 的实例作为引用作为参数。它还应返回相同的引用。这种方法允许操纵符与对 cout 插入运算符的其他调用链接或堆叠。

当你在计算机系统中存储数据项时，你使用持久存储设备，例如磁盘或 CD。“永久存储设备”这一术语也用于描述磁盘和类似设备。临时数据存储存在于计算机内存中。你可以将数据作为简单的字符流存储在磁盘（或其他持久存储设备）上。但是，通常的做法是将数据存储在数据层次结构中，该结构表示业务专业人士最常使用的数据单元大小之间的关系。数据字段表示一段数据，例如名或姓。数据记录由若干逻辑相关的数据字段组成，因为它们涉及同一实体。数据文件包含逻辑相关的记录。

要执行文件输出，你必须实例化 fstream 或 ofstream 类的自己的成员。当你调用 fstream 或 ofstream 构造函数时，可以使用文件名作为参数；构造函数随后将打开文件。如果你在实例化 fstream 或 ofstream 对象时未提供文件名作为参数，然后创建对象，则不会打开任何文件。但是，你可以稍后使用 open() 成员函数显式打开文件。文件结束指示符是指示数据输入完成的键组合。

要在程序中读取文件，你可以创建 ifstream 类的实例化对象。

除了简单的数据字段之外，在面向对象程序中，你可以将对象写入磁盘文件。因为 fstream、ifstream 和 ofstream 都是 ostream 的后代，所以类的友元函数（使用 cin 从键盘读取数据并使用 cout 向屏幕写入数据）也可以用于从文件读取和向文件写入。

顺序文件处理（按存储顺序处理记录）在必须访问文件中所有或几乎所有记录时非常高效。但是，对于交互式应用程序，你希望使用随机访问处理或直接访问处理来立即查找记录，而无需按顺序读取每条记录。

