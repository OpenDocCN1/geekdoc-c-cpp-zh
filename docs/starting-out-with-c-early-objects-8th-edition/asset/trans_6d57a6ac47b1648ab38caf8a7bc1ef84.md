

## 程序 13-20（续）

```
15         exit(1);
16     }
17
18     // Store the people data in the file
19     people[0].store(outFile);
20     people[1].store(outFile);
21     cout << "Data has been written to the file "
22         << " 'Morepeople.dat'";
23
24     // Close file
25     outFile.close();
26     return 0;
27 }
```

程序 13-21 打开由程序 13-20 创建的文件，反序列化文件中的两个对象，并在屏幕上显示它们。

## 程序 13-21

```
1 //This program demonstrates object deserialization.
2 #include "serialization.h"
3 int main()
4 {
5     const int NUM_PEOPLE = 2;
6     Person people[NUM_PEOPLE];
7     // Open a file and load the array of people
8     ifstream inFile("MorePeople.dat", ios::binary);
9     if(!inFile)
10    {
11        cout << "The input file cannot be opened";
12        exit(1);
13    }
14
15    // Read the data from the file
16    for (int k = 0; k < NUM_PEOPLE; k++)
17        people[k].load(inFile);
18
19    // Display the data
20    for (int k = 0; k < NUM_PEOPLE; k++)
21        people[k].display();
22
23    // Close the file
24    inFile.close();
25    return 0;
26 }
```

## 程序输出

Joseph X Puff
年龄 : 32
Louise Y Me
年龄 : 28

## 13.9 汇总：文件合并与颜色编码的 HTML

假设你有两个文件，每个文件包含一个已排序的名称列表，每个名称独占一行，如表 13-7 所示。

| 黑色文件 | 蓝色文件 |
| :--- | :--- |
| Abrams, Elaine | Avon, Martha |
| Bostrom, Andy | Gomez, Diane |
| Potus, Nicholas | Pistachio, Mary |
| Radon, Joseph | Rhodes, Peter |
| Williams, Nancy | Wilson, Zelda |
| | Zazinski, Pete |

你希望将两个文件的内容合并到一个文件中，使合并后的文件按字母顺序排序。你还希望人们能一眼看出合并文件中的每一行来自哪两个原始文件之一。实现这一点的方法之一是对原始文件进行颜色编码，然后以源文件的颜色显示合并文件中的每一行：

- Abrams, Elaine
- Avon, Martha
- Bostrom, Andy
- Gomez, Diane
- Pistachio, Mary
- Potus, Nicholas
- Radon, Joseph
- Rhodes, Peter
- Williams, Nancy
- Wilson, Zelda
- Zazinski, Pete

为实现此目的，我们将输出文件编码为 HTML，并安排浏览器以适当的颜色显示每一行。这可以通过所谓的 CSS 样式来完成。我们将使用 HTML span 元素来包围一行，然后使用 CSS style 属性为 span 元素的内容着色。对于上面显示的两个文件，我们的程序将生成以下输出：

```
<span style = "color:black"> Abrams, Elaine <br/> </span>
<span style = "color:blue"> Avon, Martha <br/> </span>
<span style = "color:black"> Bostrom, Andy <br/> </span>
<span style = "color:blue"> Gomez, Diane <br/> </span>
<span style = "color:blue"> Pistachio, Mary <br/> </span>
<span style = "color:black"> Potus, Nicholas <br/> </span>
<span style = "color:black"> Radon, Joseph <br/> </span>
<span style = "color:blue"> Rhodes, Peter <br/> </span>
<span style = "color:black"> Williams, Nancy <br/> </span>
<span style = "color:blue"> Wilson, Zelda <br/> </span>
<span style = "color:blue"> Zazinski, Pete <br/> </span>
```

`<br/>` HTML 元素表示换行。

我们解决此问题的方案将使用 fstream 的一个子类，该子类具有在 HTML span 元素内写入字符串的成员函数。span 元素将指定浏览器应使用的颜色来显示字符串：

```
class ColorCodedStream : public fstream
{
public:
    void writeInColor(string str, string aColor)
    {
        *this << "<span style = \"color:\" + aColor + "\"> ";
        *this << str << " <br/> ";
        *this << "</span>\n";
    }
};
```

我们的程序需要打开两个文件用于读取和第三个文件用于写入。为避免代码重复，我们编写一个函数

```
void openFile(fstream &file, string descr);
```

该函数接受一个文件对象和一个描述（"black"、"blue" 或 "output"），提示用户输入文件名，然后打开文件。描述为 "black" 或 "blue" 的文件以输入方式打开，而描述为 "output" 的文件以输出方式打开。

我们的程序还使用库函数

```
getline(istream &in, string &str);
```

以一次一行的方式从输入文件读取字符串。程序有两个变量

```
string blackInput, blueInput
```

它们用于保存从相应文件最后读取的行。由于读取可能失败，程序在使用最后读取的输入之前会测试每个文件对象是否有错误。例如，代码

```
if (blackFile && !blueFile)
{
    // Only blackInput is good
    outputFile.writeInColor(blackInput, "black");
    getline(blackFile, blackInput);
}
```

确定从黑色文件的最后一次读取成功而蓝色文件读取失败，因此它处理来自黑色文件的输入。在将黑色文件的输入写出后，会再次读取黑色文件以准备循环的下一次迭代。当程序无法从任一文件读取更多数据时（在行 39 开始的循环顶部检查此项）程序终止。

## 程序 13-22

```
// This program demonstrates file merging and the use
// of CSS to determine text colors in HTML documents.
#include <stdlib.h>
#include <iostream>
#include <fstream>
#include <string>
using namespace std;

// This subclass of fstream adds the ability to
// write a string that is automatically embedded
// in an HTML span element with a color specification
// style
class ColorCodedStream : public fstream
{
public:
   void writeInColor(string str, string aColor)
   {
      *this << "<span style = \"color:\" + aColor + "\"> ";
      *this << str << " <br/> ";
      *this << "</span>\n";
   }
};

void openFile(fstream &file, string descr); // Prototype

int main()
{
   ColorCodedStream outputFile;
   fstream blackFile, blueFile;
   openFile(blackFile, "black");
   openFile(blueFile, "blue");
   openFile(outputFile, "output");

   string blackInput, blueInput;
   // read the first line from each file
   getline(blackFile, blackInput); // Read black file into buffer
   getline(blueFile, blueInput); // Read blue file into buffer

   while (blackFile || blueFile)
   {
      if (blackFile && blueFile)
      {
         // Both buffers have fresh data
         if (blackInput <= blueInput)
         {
            outputFile.writeInColor(blackInput, "black");
            getline(blackFile, blackInput);
         }
         else
         {
            outputFile.writeInColor(blueInput, "blue");
            getline(blueFile, blueInput);
         }
      }
      if (blackFile && !blueFile)
      {
      // Only blackInput is good
      outputFile.writeInColor(blackInput, "black");
      getline(blackFile, blackInput);
      }
      if (blueFile && !blackFile)
      {
      // Only blueInput is good
      outputFile.writeInColor(blueInput, "blue");
      getline(blueFile, blueInput);
      }
   }
   return 0;
}
//**********************************************************************
// Opens a specified file for reading or writing. The descr argument *
// is used in prompting for the name of the file.
//**********************************************************************
void openFile(fstream &file, string descr)
{
string fileName;
cout << "Enter the name of the " << descr << " file: ";
cin >> fileName;

// Determine whether the file should be opened for reading
// or writing based on the description (descr)
if (descr == "output")
file.open(fileName.data(), ios::out);
else
file.open(fileName.data(), ios::in);

// Check if file open was successful
if (!file)
{
cout << "Cannot open the file " << fileName;
exit(1);
}
}
```

## 示例程序交互（用户输入以粗体显示）

输入黑色文件的名称：blackfile.txt[Enter]
输入蓝色文件的名称：bluefile.txt[Enter]
输入输出文件的名称：mergedfile.html[Enter]

输出文件的内容可以在浏览器中查看。

