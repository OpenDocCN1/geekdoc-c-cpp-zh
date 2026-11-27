

## 12.5 用于读写文件的成员函数

概念：文件流对象具有用于更专业文件读写的成员函数。

如果空白字符是文件数据的一部分，那么当文件由 >> 运算符读取时会出现问题。因为该运算符将空白字符视为分隔符，所以它不会读取它们。例如，考虑文件 murphy.txt，其中包含以下数据：

Jayne Murphy
47 Jones Circle
Almond, NC 28702

### 图 12-5

| J | a | y | n | e |   | M | u | r | p | h | y | \n | 4 | 7 |   |   |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
|   | J | o | n | e | s |   | C | i | r | c | l | e | \n | A |   |   |
| I | m | o | n | d | , |   | N | C |   |   |   | 2 | 8 | 7 | 0 |   |
| 2 | \n | <EOF> |   |   |   |   |   |   |   |   |   |   |   |   |   |   |

使用 >> 运算符引起的问题在程序 12-7 的输出中很明显。

### 程序 12-7

```
// This program demonstrates how the >> operator should not
// be used to read data that contain whitespace characters
// from a file.
#include <iostream>
#include <fstream>
#include <string>
using namespace std;

int main()
{
  string input; // To hold file input
  fstream nameFile; // File stream input object

  // Open the file in input mode.
  nameFile.open("murphy.txt", ios::in);
  // If the file was successfully opened, continue.
  if (nameFile)
  {
     // Read the file contents.
     while (nameFile >> input)
     {
        cout << input;
     }

     // Close the file.
     nameFile.close();
  }
  else
  {
     cout << "ERROR: Cannot open file.\n";
  }
  return 0;
}
```

### 程序输出

JayneMurphy47JonesCircleAlmond, NC28702

### getline 函数

程序 12-7 的问题可以通过使用 getline 函数来解决。该函数读取一“行”数据，包括空白字符。以下是该函数调用的示例：

```
getline(dataFile, str, '\n');
```

该语句中的三个参数说明如下：

- **dataFile**: 这是文件流对象的名称。它指定要从中读取数据的流对象。
- **str**: 这是一个字符串对象的名称。从文件中读取的数据将存储在此处。
- **'\n'**: 这是你选择的分隔字符。如果遇到此分隔符，将导致函数停止读取。（此参数是可选的。如果省略，'\n' 是默认值）。

该语句是一条指令，用于从文件中读取一行字符。该函数将读取直到遇到 \n。这一行字符将存储在 str 对象中。

程序 12-8 是程序 12-7 的修改版本。它使用 getline 函数从文件中读取整行数据。

### 程序 12-8

```
// This program uses the getline function to read a line of
// data from the file.
#include <iostream>
#include <fstream>
#include <string>
using namespace std;

int main()
{
    string input; // To hold file input
    fstream nameFile; // File stream object

    // Open the file in input mode.
    nameFile.open("murphy.txt", ios::in);

    // If the file was successfully opened, continue.
    if (nameFile)
    {
        // Read an item from the file.
        getline(nameFile, input);

        // While the last read operation
        // was successful, continue.
        while (nameFile)
        {
            // Display the last item read.
            cout << input << endl;

            // Read the next item
            getline(nameFile, input);
        }

        // Close the file.
        nameFile.close();
    }
    else
    {
        cout << "ERROR: Cannot open file.\n";
    }

    return 0;
}
```

### 程序输出

Jayne Murphy
47 Jones Circle
Almond, NC 28702

因为在程序 12-8 中省略了 getline 函数的第三个参数，所以其默认值是 \n。有时你可能希望指定另一个分隔符。例如，考虑一个包含多个姓名和地址的文件，其内部格式如下：

### names2.txt 的内容

```
Jayne Murphy$47 Jones Circle$Almond, NC 28702
$Bobbie Smith$
217 Halifax Drive$Canton, NC 28716
$Bill Hammet$PO Box 121$
Springfield, NC 28357
$
```

可以将此文件视为由三条记录组成。记录是关于单个项目的完整数据集。此外，上述文件中的记录由三个字段组成。第一个字段是该人的姓名。第二个字段是该人的街道地址或邮政信箱号码。第三个字段包含该人的城市、州和邮政编码。请注意，每个字段以 $ 字符结尾，每条记录以 \n 字符结尾。程序 12-9 演示了如何使用 getline 函数来检测 $ 字符。

### 程序 12-9

```
// This file demonstrates the getline function with
// a specified delimiter.
#include <iostream>
#include <fstream>
#include <string>
using namespace std;

int main()
{
   string input; // To hold file input

   // Open the file for input.
   fstream dataFile("names2.txt", ios::in);

   // If the file was successfully opened, continue.
   if (dataFile)
   {
      // Read an item using $ as a delimiter.
      getline(dataFile, input, '$');

      // While the last read operation
      // was successful, continue.
      while (dataFile)
      {
         // Display the last item read.
         cout << input << endl;

         // Read an item using $ as a delimiter.
         getline(dataFile, input, '$');
      }

      // Close the file.
      dataFile.close();
   }
   else
   {
      cout << "ERROR: Cannot open file.\n";
   }

   return 0;
}
```

### 程序输出

Jayne Murphy
47 Jones Circle
Almond, NC 28702

Bobbie Smith
217 Halifax Drive
Canton, NC 28716

Bill Hammett
PO Box 121
Springfield, NC 28357

请注意，标记每条记录结束的 \n 字符也是输出的一部分。它们会在屏幕上打印一个额外的空行，以分隔记录。

> 注意：当使用可打印字符（如 $）来分隔文件中的数据时，请务必选择不会实际出现在数据本身中的字符。由于任何人的姓名或地址中不太可能包含 $ 字符，因此它是一个可接受的分隔符。但是，如果文件中包含美元金额，则会选择另一个分隔符。

### get 成员函数

文件流对象的 get 成员函数也很有用。它从文件中读取一个字符。以下是其用法示例：

```
inFile.get(ch);
```

在此示例中，ch 是一个 char 变量。将从文件中读取一个字符并存储在 ch 中。程序 12-10 显示了在完整程序中使用该函数。系统会提示用户输入文件名。打开文件后，在循环中使用 get 函数一次读取文件内容的一个字符。

### 程序 12-10

```
// This program asks the user for a file name. The file is
// opened and its contents are displayed on the screen.
#include <iostream>
#include <fstream>
#include <string>
using namespace std;

int main()
{
   string fileName; // To hold the file name
   char ch; // To hold a character
   fstream file; // File stream object

   // Get the file name
   cout << "Enter a file name: ";
   cin >> fileName;

   // Open the file.
   file.open(fileName.c_str(), ios::in);

   // If the file was successfully opened, continue.
   if (file)
   {
      // Get a character from the file.
      file.get(ch);

      // While the last read operation was
      // successful, continue.
      while (file)
      {
         // Display the last character read.
         cout << ch;

         // Read the next character
         file.get(ch);
      }

      // Close the file.
      file.close();
   }
   else
   {
      cout << fileName << " could not be opened.\n";
   }
   return 0;
}
```

程序 12-10 将显示任何文件的内容。get 函数甚至会读取空白字符，因此所有字符都将按其在文件中出现的方式完整显示。

### put 成员函数

put 成员函数将一个字符写入文件。以下是其用法示例：

```
outFile.put(ch);
```

在此语句中，假设变量 ch 是一个 char 变量。其内容将写入与文件流对象 outFile 关联的文件。程序 12-11 演示了 put 函数。

### 程序 12-11

```
// This program demonstrates the put member function.
#include <iostream>
#include <fstream>
using namespace std;

int main()
{
  char ch; // To hold a character

// Open the file for output.
fstream dataFile("sentence.txt", ios::out);

cout << "Type a sentence and be sure to end it with a ";
cout << "period.\n";

// Get a sentence from the user one character at a time
// and write each character to the file.
cin.get(ch);
while (ch != '.')
{
dataFile.put(ch);
cin.get(ch);
}
}

