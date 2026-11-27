

outFile.write((char*)&lot, sizeof(lot));
}

// Read the data in the format written by *
// the write member function. *
void Person::load(fstream &inFile)
{
    char inputBuffer[SIZE]; // Used to read name
    static char buffer[SIZE]; // Used to read name
    inFile.read((char *)inputBuffer, sizeof(inputBuffer));
    // First get length and data for fname.
    int firstNameLength;
    inFile.read((char *)&firstNameLength, sizeof(firstNameLength));
    inFile.read(inputBuffer, firstNameLength);
    inputBuffer[firstNameLength] = '\0';
    // Read the data for fname into a local buffer.
    // Null terminate the buffer.
    buffer[firstNameLength] = '\0';
    // Use the value returned by convert constructor
    fname = buffer; // Take advantage of convert constructor
    // Do the same thing for length and data for lname.
    int lastNameLength;
    inFile.read((char *)&lastNameLength, sizeof(lastNameLength));
    inFile.read(inputBuffer, lastNameLength);
    inputBuffer[lastNameLength] = '\0';
    lname = buffer;
    name = buffer;
}

我们使用两个独立的程序来演示 Person 类的序列化功能。程序 13-25 不产生任何屏幕输出，它创建一个包含两个对象的数组，对它们进行序列化，并将它们写入文件。

程序 13-25

// This program demonstrates object serialization.
#include <iostream>
#include <fstream>
#include <iomanip>
#include <string>
using namespace std;

struct Person
{
    char name[20];
    int age;
};

int main()
{
    Person person;
    fstream file("people.dat", ios::in | ios::binary);
    if (!file)
    {
        cout << "Error opening file. Program aborting.\n";
        return 0;
    }

    cout << "Reading data from file...\n";
    file.read(reinterpret_cast<char *>(&person), sizeof(person));
    while (file)
    {
        cout << "Name: " << person.name << endl;
        cout << "Age: " << person.age << endl << endl;
        file.read(reinterpret_cast<char *>(&person), sizeof(person));
    }

    file.close();
    return 0;
}

**图 13-26** 打开由 **程序 13-25** 创建的文件，反序列化文件中的两个对象，并在屏幕上显示它们。

**程序 13-26**

/*This program demonstrates object serialization,
   #include "Serialization.h"
   int main()
   {
      const int NUM_PEOPLE = 3;
      Person people[NUM_PEOPLE] = 
      {
         Person("Joseph", "K", "Ruff", 28),
         Person("Marcia", "V", "St", 29),
         Person("Lucinda", "V", "Ruff", 28)
      };
      // Open the output file.
      fstream outFile("people.dat", ios::out | ios::binary);
      if (!outFile)
      {
         cout << "The input file cannot be opened.";
         return 0;
      }
      // Write the data to the file.
      for (int i = 0; i < NUM_PEOPLE; i++)
         outFile.write(reinterpret_cast<char *>
         (&people[i]), sizeof(people[i]));
      // Display the data.
      for (int i = 0; i < NUM_PEOPLE; i++)
         people[i].display();
      // Close the file.
      outFile.close();
      return 0;
   }
*/

程序输出
Joseph K Ruff
Marcia V St
Lucinda V Ruff
Age: 28

## 13.11 将所有内容整合在一起：文件合并和颜色编码的 HTML

假设你有两个文件，每个文件包含一个已排序的姓名列表，每个姓名独占一行，如表 13-10 所示。

| 黑色文件 | 蓝色文件 |
|---|---|
| Abrams, Bruce | Aron, Marsha |
| Brown, Andy | Gomez, Denise |
| Carlson, Eric | Harris, Henry |
| Radon, Joseph | Shoda, Peter |
| Williams, Nancy | Wilson, Zelda |
| | Zamora, Perry |

你希望将两个文件的内容合并到一个文件中，使合并后的文件按字母顺序排序。你还希望能够在合并后的文件中分辨每一行来自哪个原始文件。实现这一点的方法之一是对原始文件进行颜色编码，然后使用源文件的颜色对合并文件中的行进行颜色编码。

- Abcain, Elaine
- Aze, Marsha
- Boston, Andy
- Fletcher, Mary
- Fotos, Nicholas
- Hahn, Joseph
- Williams, Nancy
- Zandstra, Zara

为了实现这一点，我们将输出文件编码为 HTML，并安排浏览器以适当的颜色显示每一行。这可以通过将每一行封装在 SPAN 中，使用 HTML span 元素封装一行，然后使用 CSS style 属性为 span 元素的内容着色来完成。对于上面示例中的两个文件，我们的程序将产生以下输出：

```
<span style = "color:black">Abcain, Elaine</span>
<span style = "color:blue">Aze, Marsha</span>
<span style = "color:black">Boston, Andy</span>
<span style = "color:blue">Fletcher, Mary</span>
<span style = "color:black">Fotos, Nicholas</span>
<span style = "color:blue">Hahn, Joseph</span>
<span style = "color:black">Williams, Nancy</span>
<span style = "color:red">Zandstra, Zara</span>
```

<br/> HTML 元素表示换行。

我们解决此问题的方案将使用 fstream 的一个子类，该子类具有一个成员函数，用于在 span 元素内写入字符串。该类将允许你指定浏览器应使用的颜色来显示字符串：

class CountedOfstream : public fstream
{
public:
    void writeStream(string &str, string &mode)
    {
        if (fail() || eof())
        {
            *this << str << " " << mode << "\n";
        }
        *this << "good";
    }
};

我们的程序需要打开两个文件用于读取和第三个文件用于写入。为了避免代码重复，我们编写一个函数 void process(ifstream &file, string &desc);

该函数接受一个文件对象和一个描述（“black”、“blue”或“output”），并使用给定名称打开文件。如果名为 "black" 的文件以输入方式打开，而描述为 "output" 的文件以输出方式打开。

我们的程序还使用库函数 getline(istream &in, string &str);

用于从输入文件一次读取一行字符串。程序有两个变量 string blackfile, bluefile;

这些变量用于保存从相应文件中最后读取的行。由于从输入文件对象读取可能会失败，我们会检查每个文件对象是否有错误。我们获取从中最后读取的输入。例如，代码

```
if (blackfile == "bluefile")
{
    // only blackfile is good
    writeStream(blackfile, "black");
    getline(blackfile, blackfile);
}
```

这表明从黑色文件的最后一次读取成功，而从蓝色文件的读取失败。在将黑色文件的输入写出后，会再次读取黑色文件以准备循环的下一次迭代。当程序到达任一文件的文件末尾数据时，在行 39 开头的循环顶部检查文件，程序终止。

## 程序 13-27

// This program demonstrates file merging and the use
// of the RGB class to set text colors in HTML documents.
#include <iostream>
#include <fstream>
#include <cstdlib>
using namespace std;

// Function prototypes
void openFile(fstream &, string, ios::openmode); // Prototype

// This class of functions adds the ability to
// set colors in HTML output. It is automatically called
// if in HTML mode element with a color specification
// is used.
class ColorModeStream
{
public:
    void setColor(ostream &stream, string color)
    {
        void writeIt(ostream &stream, string color)
        {
            if (color == "red") stream << "<color=\"red\">" << endl;
            else if (color == "blue") stream << "<color=\"blue\">" << endl;
            else if (color == "green") stream << "<color=\"green\">" << endl;
            else stream << "<color=\"black\">" << endl;
        }
    }
};
void openFile(fstream &file, string desc, ios::openmode); // Prototype
int main()
{
}

28 ColorModeStream outputFile;
29 fopen_s(&blueFile, "bluefile");
30 fopen_s(&blackFile, "blackfile");
31 openFile(&blackFile, "wb");
32 openFile(&outputFile, "wb");
33 
34 string blackInput, blueInput;
35 // string blackInput, blueInput;
36 getline(blackFile, blackInput); // Read black file into buffer
37 getline(blueFile, blueInput); // Read blue file into buffer
38 
39 while (blackFile || blueFile) {
40 
41 if (blackFile == blueFile) {
42 
43 // Both sources have fresh data
44 if (blackInput == blackInput) {
45 outputFile.writeColor(blackInput, "black");
46 getline(blackFile, blackInput);
47 
48 } else {
49 
50 outputFile.writeColor(blueInput, "blue");
51 getline(blueFile, blueInput);
52 
53 }
54 
55 if (blackFile == blueFile) {
56 
57 // Only blackfile is good
58 outputFile.writeColor(blackInput, "black");
59 getline(blackFile, blackInput);
60 }

