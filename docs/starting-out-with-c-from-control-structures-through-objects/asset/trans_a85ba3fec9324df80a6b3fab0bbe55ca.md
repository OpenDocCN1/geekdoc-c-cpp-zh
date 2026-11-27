
注意文件输出的格式与 cout 格式化屏幕输出的方式相同。程序 12-4 展示了如何使用 setw 流操纵器将文件输出格式化为列。

### 程序 12-4

```cpp
// This program writes three rows of numbers to a file.
#include <iostream>
#include <fstream>
#include <iomanip>
using namespace std;

int main()
{
   const int ROWS = 3; // Rows to write
   const int COLS = 3; // Columns to write
   int nums[ROWS][COLS] = { 2897, 5, 837,
                            34, 7, 1623,
                            390, 3456, 12 };
   fstream outFile("table.txt", ios::out);
   // Write the three rows of numbers with each
   // number in a field of 8 character spaces.
   for (int row = 0; row < ROWS; row++)
   {
      for (int col = 0; col < COLS; col++)
         outFile << setw(8) << nums[row][col];
      outFile << endl;
   }
   outFile.close();
   cout << "Done.\n";
   return 0;
}
```

### 文件 table.txt 的内容

| 2897 | 5 | 837 |
| 34 | 7 | 1623 |
| 390 | 3456 | 12 |

图 12-4 显示了字符在文件中的显示方式。

### 图 12-4

![](img/cb50af9c16179642c9b2f83307a76847_686_0.png)

## 12.3 将文件流对象传递给函数

**概念：** 文件流对象可以通过引用传递给函数。

编写实际程序时，你希望为文件操作创建模块化代码。文件流对象可以传递给函数，但应始终按引用传递。下面所示的 openFile 函数使用 fstream 引用对象参数：

```cpp
bool openFileIn(fstream &file, string name)
{
   bool status;
   file.open(name.c_str(), ios::in);
   if (file.fail())
      status = false;
   else
      status = true;
   return status;
}
```

文件流对象的内部状态在几乎每次操作后都会发生变化。应始终按引用将它们传递给函数，以确保内部一致性。程序 12-5 展示了如何将文件流对象作为参数传递给函数的示例。

视频笔记
将文件流对象传递给函数

### 程序 12-5

```cpp
// This program demonstrates how file stream objects may
// be passed by reference to functions.
#include <iostream>
#include <fstream>
#include <string>
using namespace std;

// Function prototypes
bool openFileIn(fstream &, string);
void showContents(fstream &);

int main()
{
   fstream dataFile;

   if (openFileIn(dataFile, "demofile.txt"))
   {
      cout << "File opened successfully.\n";
      cout << "Now reading data from the file.\n\n";
      showContents(dataFile);
      dataFile.close();
   }
   cout << "\nDone.\n";
   return 0;
}
else
cout << "File open error!" << endl;

return 0;
}
//////////////////////////////////////////////
// Definition of function openFileIn. Accepts a reference *
// to an fstream object as an argument. The file is opened *
// for input. The function returns true upon success, false *
// upon failure. *
//////////////////////////////////////////////

bool openFileIn(fstream &file, string name)
{
   file.open(name.c_str(), ios::in);
   if (file.fail())
      return false;
   else
      return true;
}

//////////////////////////////////////////////
// Definition of function showContents. Accepts an fstream *
// reference as its argument. Uses a loop to read each name *
// from the file and displays it on the screen. *
//////////////////////////////////////////////

void showContents(fstream &file)
{
   string line;
   while (file >> line)
   {
      cout << line << endl;
   }
}
```

### 程序输出

文件已成功打开。
正在从文件读取数据。

Jones
Smith
Willis
Davis

完成。

## 12.4 更详细的错误测试

**概念：** 所有流对象都具有指示流状态的错误状态位。

所有流对象都包含一组充当标志的位。这些标志指示流的当前状态。表 12-4 列出了这些位。

| 位 | 描述 |
| :--- | :--- |
| ios::eofbit | 遇到输入流末尾时设置。 |
| ios::failbit | 尝试的操作失败时设置。 |
| ios::hardfail | 发生不可恢复错误时设置。 |
| ios::badbit | 尝试无效操作时设置。 |
| ios::goodbit | 当上述所有标志均未设置时设置。指示流处于良好状态。 |

可以通过表 12-5 列出的成员函数来测试这些位。（你已经了解过 fail() 函数。）表中列出的函数之一 clear() 可用于设置状态位。

| 函数 | 描述 |
| :--- | :--- |
| eof() | 如果设置了 eofbit 标志，则返回 true（非零），否则返回 false。 |
| fail() | 如果设置了 failbit 或 hardfail 标志，则返回 true（非零），否则返回 false。 |
| bad() | 如果设置了 badbit 标志，则返回 true（非零），否则返回 false。 |
| good() | 如果设置了 goodbit 标志，则返回 true（非零），否则返回 false。 |
| clear() | 不带参数调用时，清除上述所有标志。也可以带特定标志作为参数调用。 |

下面所示的 showState 函数接受文件流引用作为其参数。它通过显示 eof()、fail()、bad() 和 good() 成员函数的返回值来显示文件的状态：

```cpp
void showState(fstream &file)
{
    cout << " File Status:\n";
    cout << " eof bit: " << file.eof() << endl;
    cout << " fail bit: " << file.fail() << endl;
    cout << " bad bit: " << file.bad() << endl;
    cout << " good bit: " << file.good() << endl;
    file.clear(); // Clear any bad bits
}
```

程序 12-6 使用 showState 函数在各种操作后显示 testFile 的状态。首先，创建文件并将整数值 10 存储在其中。然后关闭文件并以输入模式重新打开。从文件中读取整数，然后执行第二次读取操作。因为文件中只有一个项目，第二次读取操作会导致错误：

### 程序 12-6

```cpp
1 // This program demonstrates the return value of the stream
2 // object error testing member functions.
3 #include <iostream>
4 #include <fstream>
5 using namespace std;
6
7 // Function prototype
8 void showState(fstream &);
9
10 int main()
11 {
12    int num = 10;
13
14   // Open the file for output.
15   fstream testFile("stuff.dat", ios::out);
16
17   if (testFile.fail())
18   {
19      cout << "ERROR: Cannot open the file.\n";
20      return 0;
21   }
22
23   // Write a value to the file.
24   cout << "Writing the value " << num << " to the file.\n";
25   testFile << num;
26
27   // Show the bit states.
28   showState(testFile);
29
30   // Close the file.
31   testFile.close();
32
33   // Reopen the file for input.
34   fstream testFile("stuff.dat", ios::in);
35
36   if (testFile.fail())
37   {
38      cout << "ERROR: Cannot open the file.\n";
39      return 0;
40   }
41
42   // Read the only value from the file.
43   cout << "Reading from the file.\n";
44   testFile >> num;
45   cout << "The value " << num << " was read.\n";
46
47   // Show the bit states.
48   showState(testFile);
49 // No more data in the file, but force an invalid read operation.
50 cout << "Forcing a bad read operation.\n";
51 testFile >> num;
52
53 // Show the bit states.
54 showState(testFile);
55
56 // Close the file.
57 testFile.close();
58 return 0;
59 }
60
61 //******************************************************************
62 // Definition of function showState. This function uses *
63 // an fstream reference as its parameter. The return values of *
64 // the eof(), fail(), bad(), and good() member functions are *
65 // displayed. The clear() function is called before the function *
66 // returns. *
67 //******************************************************************
68

69 void showState(fstream &file)
70 {
71 cout << "File Status:\n";
72 cout << " eof bit: " << file.eof() << endl;
73 cout << " fail bit: " << file.fail() << endl;
74 cout << " bad bit: " << file.bad() << endl;
75 cout << " good bit: " << file.good() << endl;
76 file.clear(); // Clear any bad bits
77 }
```

### 程序输出

正在将值 10 写入文件。
文件状态：
eof 位: 0
fail 位: 0
bad 位: 0
good 位: 1
正在从文件读取。
已读取值 10。
文件状态：
eof 位: 1
fail 位: 0
bad 位: 0
good 位: 1
强制执行错误读取操作。
文件状态：
eof 位: 1
fail 位: 1
bad 位: 0
good 位: 0

