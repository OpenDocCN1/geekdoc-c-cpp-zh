
## serialization.cpp 的内容

```
1 #include "serialization.h"
2
3 Person::Person(string fname, char mi,
4     string lname, int age)
5 {
6     this->fname = fname;
7     this->lname = lname;
8     this->mi = mi;
9     this->age = age;
10 }
11
12 //*****************************************************************
13 // Stores mi, age, then length of fname, *
14 // then data for fname, then length of lname, *
15 // then data for lname *
16 //*****************************************************************
17 void Person::store(ofstream &outFile)
18 {
19     outFile.write(&mi, sizeof(mi));
20     outFile.write(reinterpret_cast<char *>(&age),
21         sizeof(age));
22
23     // Write length and data for fname and lname
24     int firstNameLength = fname.length();
25     outFile.write(reinterpret_cast<char *>(&firstNameLength),
26         sizeof(int));
27     outFile.write(fname.data(), firstNameLength);
28     int lastNameLength = lname.length();
29     outFile.write(reinterpret_cast<char *>(&lastNameLength),
30         sizeof(int));
31     outFile.write(lname.data(), lastNameLength);
32 }
33
34 //*****************************************************************
35 // Reads the data in the format written by *
36 // Person::store *
37 //*****************************************************************
38 void Person::load(ifstream &inFile)
39 {
40     const int BUFFER_SIZE = 256;
41     static char buffer[256]; //used to read names
42
43     inFile.read(&mi, sizeof(mi));
44     inFile.read(reinterpret_cast<char *>(&age), sizeof(age));
45
46     // First get length and data for fname
47     int firstNameLength;
48     inFile.read(reinterpret_cast<char *>(&firstNameLength),
49         sizeof(int));
50
51     // Read the data for fname into a local buffer
52     inFile.read(buffer, firstNameLength);
// Null terminate the buffer
buffer[firstNameLength] = '\0';
fname = buffer; //take advantage of convert constructor
// Do the same thing for length and data for lname
int lastNameLength;
inFile.read(reinterpret_cast<char *>(&lastNameLength),
            sizeof(int));
inFile.read(buffer, lastNameLength);
buffer[lastNameLength] = '\0';
lname = buffer;
}
```

我们需要两个独立的程序来演示 Person 类的序列化功能。程序 13-20 不会产生任何屏幕输出，它创建一个包含两个对象的数组，对其进行序列化，并将其写入文件。

## 程序 13-20

```
// This program demonstrates object serialization.
#include "serialization.h"
int main()
{
    // Array of objects to store in file
    Person people[] =
        { Person("Joseph", 'X', "Puff", 32),
          Person("Louise", 'Y', "Me", 28)
        };
    // Open a file and store the array of people
    ofstream outFile("MorePeople.dat", ios::binary);
    if(!outFile)
    {
        cout << "The output file cannot be opened";
        exit(1);
    }
    // Store the people data in the file
    people[0].store(outFile);
    people[1].store(outFile);
    cout << "Data has been written to the file "
         << "MorePeople.dat";
    // Close file
    outFile.close();
    return 0;
}
```

程序 13-21 打开由程序 13-20 创建的文件，反序列化文件中的两个对象，并在屏幕上显示它们。

## 程序 13-21

```
//This program demonstrates object deserialization.
#include "serialization.h"
int main()
{
const int NUM_PEOPLE = 2;
Person people[NUM_PEOPLE];
// Open a file and load the array of people
ifstream inFile("MorePeople.dat", ios::binary);
if(!inFile)
{
    cout << "The input file cannot be opened";
    exit(1);
}
// Read the data from the file
for (int k = 0; k < NUM_PEOPLE; k++)
    people[k].load(inFile);
// Display the data
for (int k = 0; k < NUM_PEOPLE; k++)
    people[k].display();
// Close the file
inFile.close();
return 0;
}
```

## 程序输出

```
Joseph X Puff
Age: 32
Louise Y Me
Age: 28
```

## 13.9 将所有内容整合在一起：文件合并和颜色编码的 HTML

假设你有两个文件，每个文件都包含一个已排序的姓名列表，每个姓名独占一行，如表 13-7 所示。

### 表 13-7

| 黑色文件 | 蓝色文件 |
| :--- | :--- |
| Abrams, Elaine | Avon, Martha |
| Bostrom, Andy | Gomez, Diane |
| Potus, Nicholas | Pistachio, Mary |
| Radon, Joseph | Rhodes, Peter |
| Williams, Nancy | Wilson, Zelda |
| | Zazinski, Pete |

你希望将两个文件的内容合并到一个文件中，使合并后的文件按字母顺序排序。你还希望人们能一眼看出合并文件中的每一行来自哪个原始文件。实现这一点的一种方法是对原始文件进行颜色编码，然后以源文件的颜色显示合并文件中的每一行：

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

为实现此目标，我们将输出文件编码为 HTML，并安排浏览器以适当的颜色显示每一行。这可以通过所谓的 CSS 样式来完成。我们将使用 HTML span 元素来包围一行，然后使用 CSS style 属性为 span 元素的内容着色。对于上面显示的两个文件，我们的程序将生成以下输出：

```
<span style = "color:black"> Abrams, Elaine <br/></span>
<span style = "color:blue"> Avon, Martha <br/></span>
<span style = "color:black"> Bostrom, Andy <br/></span>
<span style = "color:blue"> Gomez, Diane <br/></span>
<span style = "color:blue"> Pistachio, Mary <br/></span>
<span style = "color:black"> Potus, Nicholas <br/></span>
<span style = "color:black"> Radon, Joseph <br/></span>
<span style = "color:blue"> Rhodes, Peter <br/></span>
<span style = "color:black"> Williams, Nancy <br/></span>
<span style = "color:blue"> Wilson, Zelda <br/></span>
<span style = "color:blue"> Zazinski, Pete <br/></span>
```

`<br/>` HTML 元素表示换行。

我们解决此问题的方案将使用 fstream 的一个子类，该子类具有一个成员函数，用于在 HTML span 元素内写入字符串。span 元素将指定浏览器应使用的颜色来显示字符串：

```
class ColorCodedStream : public fstream
{
public:
void writeInColor(string str, string aColor)
{
*this << "<span style = \"color:\" + aColor + \"> ";
*this << str << " <br/> ";
*this << "</span>\n";
}
};
```

我们的程序需要打开两个文件用于读取和第三个文件用于写入。为避免代码重复，我们编写一个函数

```
void openFile(fstream &file, string descr);
```

该函数接受一个文件对象和一个描述（"black"、"blue" 或 "output"），提示用户输入文件名，然后打开文件。描述为 "black" 或 "blue" 的文件以输入模式打开，而描述为 "output" 的文件以输出模式打开。

我们的程序还使用库函数

```
getline(istream &in, string &str);
```

用于从输入文件一次读取一行字符串。程序有两个变量

```
string blackInput, blueInput
```

这些变量用于保存从相应文件中最后读取的一行。由于读取可能失败，程序在使用从文件中最后读取的输入之前，会先测试每个文件对象是否有错误。例如，代码

```
if (blackFile && !blueFile)
{
    // Only blackInput is good
    outputFile.writeInColor(blackInput, "black");
    getline(blackFile, blackInput);
}
```

判断从黑色文件的最后一次读取成功，而从蓝色文件的读取失败，因此处理来自黑色文件的输入。在将黑色文件的输入写出后，会再次读取黑色文件，为循环的下一次迭代做准备。当程序无法再从任一文件读取数据时（这在从第 39 行开始的循环顶部进行检查），程序终止。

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
```
