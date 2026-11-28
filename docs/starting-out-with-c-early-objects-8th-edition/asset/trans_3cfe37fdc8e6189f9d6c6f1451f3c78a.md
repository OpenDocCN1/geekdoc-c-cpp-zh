

## 程序 13-6（续）

```
fstream nameFile;
string input;
// Open the file
nameFile.open("murphy.txt", ios::in);
if (!nameFile)
{
    cout << "File open error!" << endl;
    return 0;
}
// Read first line of the file
getline(nameFile, input);
while (nameFile)
{
    // If successful, print line and read another line
    cout << input << endl;
    getline(nameFile, input);
}
// Close the file
nameFile.close();
return 0;
}
```

## 程序屏幕输出

Jayne Murphy
47 Jones Circle
Almond, NC 28702

因为在程序 13-6 中省略了 getline 函数的第三个参数，其默认值为 \n。有时你可能希望指定另一个分隔符。例如，考虑一个包含多个姓名和地址的文件，其内部格式如下：

## addresses.txt 的内容

Jayne Murphy$47 Jones Circle$Almond, NC 28702\n$Bobbie Smith$
217 Halifax Drive$Canton, NC 28716\n$Bill Hammet$PO Box 121$
Springfield, NC 28357\n$

可以将此文件视为由三条记录组成。记录是关于单个项目的完整信息集。此外，文件中的记录由三个字段组成。第一个字段是人的姓名。第二个字段是人的街道地址或邮政信箱号码。第三个字段包含人的城市、州和邮政编码。请注意，每个字段以 $ 字符结尾，每条记录以 \n 字符结尾。程序 13-7 演示了如何使用 getline 函数来检测 $ 字符。

## 程序 13-7

```
// This file demonstrates the getline function with a
// user-specified delimiter.
#include <iostream>
#include <string>
#include <fstream>
using namespace std;

int main()
{
   // Variable needed to read file
   string input;

   // Open the file
   fstream dataFile("addresses.txt", ios::in);
   if (!dataFile)
   {
      cout << "Error opening file.";
      return 0;
   }

   // Read lines terminated by '$' sign and output
   getline(dataFile, input, '$');
   while (!dataFile.fail())
   {
      cout << input << endl;
      getline(dataFile, input, '$');
   }

   // Close the file.
   dataFile.close();
   return 0;
}
```

## 程序输出

Jayne Murphy
47 Jones Circle
Almond, NC 28702

Bobbie Smith
217 Halifax Drive
Canton, NC 28716

Bill Hammet
PO Box 121
Springfield, NC 28357

请注意，标记每条记录结束的 \n 字符也是输出的一部分。它们会在屏幕上打印一个额外的空行，从而分隔记录。

> 注意：在使用诸如 $ 之类的可打印字符来分隔文件中的信息时，请务必选择一个不会实际出现在信息本身中的字符。由于任何人的姓名或地址中不太可能包含 $ 字符，因此它是一个可接受的分隔符。但是，如果文件中包含美元金额，则会选择另一个分隔符。

## get 成员函数家族

输入类 ifstream、fstream 和 istringstream 中的每一个都有一组 get 成员函数，可用于读取单个字符：

```
int get();
istream& get(char& c);
```

第一个版本读取一个字符。如果成功，返回表示所读字符的整数代码。如果不成功，它会在流上设置错误代码并返回特殊值 EOF。以下程序使用 get 函数将文件复制到屏幕。当 get() 返回 EOF 时，第 27–32 行的循环终止。

![](img/34e6087a6b084e502c9233c5b61bc3ee_879_0.png)

## 程序 13-8

```
// This program demonstrates the use of the get member
// functions of the istream class
#include <iostream>
#include <string>
#include <fstream>
using namespace std;

int main()
{
   // Variables needed to read file one character at a time
   string fileName;
   fstream file;
   char ch;   // character read from the file

   // Get file name and open file
   cout << "Enter a file name: ";
   cin >> fileName;

   file.open(fileName.c_str(), ios::in);
   if (!file)
   {
      cout << fileName << " could not be opened.\n";
      return 1;
   }
```

## 程序 13-8（续）

```
// Read file one character at a time and echo to screen
ch = file.get();
while (ch != EOF)
{
    cout << ch;
    ch = file.get();
}
// Close file
file.close();
return 0;
}
```

程序 13-8 将显示任何文件的内容。因为 get 函数不会跳过空白字符，所有字符都将按其在文件中出现的方式显示。

get 的第二个版本接受一个字符变量的引用以读取其中，并返回读取的流。如果使用此版本的函数，必须测试流以确定操作是否成功。如果用以下代码替换第 27–32 行，程序 13-8 的行为不会改变：

```
file.get(ch);
while (!file.fail())
{
    cout << ch;
    file.get(ch);
}
```

## peek 成员函数

peek 成员函数与 get 类似，但有一个重要区别。当调用 get 函数时，它返回输入流中下一个可用字符，并从流中删除该字符。相比之下，peek 函数返回下一个可用字符的副本，而不将其从流中删除。因此，get() 从文件中读取一个字符，而 peek() 只是“查看”下一个字符而不实际读取它。要了解区别，假设新打开的文件包含字符串 "abc"。那么语句序列

```
char ch = inFile.get(); // Read a character
cout << ch; // Output the character
ch = inFile.get(); // Read another character
cout << ch; // Output the character
```

将在屏幕上打印两个字符 "ab"。然而，语句

```
char ch = inFile.peek(); // Return the next character without reading it
cout << ch; // Output the character
ch = inFile.get(); // Now read the next character
cout << ch; // Output the character
```

将在屏幕上打印两个字符 "aa"。

当你需要在实际读取之前了解即将读取的数据类型，以便决定使用最佳输入方法时，peek 函数非常有用。如果数据是数值，最好使用流提取运算符 >> 读取，但如果数据是非数字字符序列，则应使用 get 或 getline 读取。以下程序使用 peek 函数制作文件的修改副本，将文件中出现的每个整数值加一。

## 程序 13-9

```
// This program demonstrates the peek member function.
#include <iostream>
#include <string>
#include <fstream>
using namespace std;

int main()
{
   // Variables needed to read characters and numbers
   char ch;
   int number;

   // Variables for file handling
   string fileName;
   fstream inFile, outFile;

   // Open the file to be modified
   cout << "Enter a file name: ";
   cin >> fileName;
   inFile.open(fileName.c_str(), ios::in);
   if (!inFile)
   {
      cout << "Cannot open file " << fileName;
      return 1;
   }

   // Open the file to receive the modified copy
   outFile.open("modified.txt", ios::out);
   if (!outFile)
   {
      cout << "Cannot open the output file.";
      return 2;
   }

   // Copy the input file one character at a time
   // except numbers in the input file must have 1
   // added to them

   // Peek at the first character
   ch = inFile.peek();
   while (ch != EOF)
   {
      // Examine current character
      if (isdigit(ch))
      {
```

## 程序 13-9（续）

```
// Numbers should be read with >>
inFile >> number;
outFile << number + 1;
}
else
{
    // Just a simple character, read it and copy it
    ch = inFile.get();
    outFile << ch;
}
// Peek at the next character from input file
ch = inFile.peek();
}
// Close the files
inFile.close();
outFile.close();
return 0;
}
```

## 示例输入文件

Amy is 23 years old. Robert is 50 years old. The difference between their ages is 27 years. Amy was born in 1986.

## 给定示例输入文件的程序输出

Amy is 24 years old. Robert is 51 years old. The difference between their ages is 28 years. Amy was born in 1987.

程序无法预先知道下一个要读取的字符是开始数字的数字（在这种情况下，应使用流提取运算符 >> 读取整个数字），还是仅仅是普通的非数字字符（在这种情况下，应使用对 get() 成员函数的调用来读取该字符）。因此，程序使用 peek() 在不实际读取字符的情况下检查字符（第 38 行和第 55 行）。如果字符是数字，则调用提取运算符来读取以该字符开头的数字（第 44–46 行）。否则，使用对 get() 的调用读取该字符（第 50–52 行）并将其复制到目标文件。

## put 成员函数

输出流类 ofstream、fstream 和 ostrstream 中的每一个都有一个成员函数

```
ostream& put(int c);
```

它接受字符的整数代码并将相应的字符写入流。你可以将 put 视为输入流 get 函数的输出流对应物。例如，以下简单程序在屏幕上打印 AB。

