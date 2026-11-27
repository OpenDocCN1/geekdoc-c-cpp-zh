

```cpp
// Array sizes
const int NAME_SIZE = 51, ADDR_SIZE = 51, PHONE_SIZE = 14;

// Declare a structure for the record.
struct Info
{
    char name[NAME_SIZE];
    int age;
    char address1[ADDR_SIZE];
    char address2[ADDR_SIZE];
    char phone[PHONE_SIZE];
};

int main()
{
    Info person; // To hold info about a person
    char again; // To hold Y or N

    // Open a file for binary output.
    fstream people("people.dat", ios::out | ios::binary);

    do
    {
        // Get data about a person.
        cout << "Enter the following data about a "
             << "person:\n";
        cout << "Name: ";
        cin.getline(person.name, NAME_SIZE);
        cout << "Age: ";
        cin >> person.age;
        cin.ignore(); // Skip over the remaining newline.
        cout << "Address line 1: ";
        cin.getline(person.address1, ADDR_SIZE);
        cout << "Address line 2: ";
        cin.getline(person.address2, ADDR_SIZE);
        cout << "Phone: ";
        cin.getline(person.phone, PHONE_SIZE);

        // Write the contents of the person structure to the file.
        people.write(reinterpret_cast<char *>(&person),
                     sizeof(person));

        // Determine whether the user wants to write another record.
        cout << "Do you want to enter another record? ";
        cin >> again;
        cin.ignore(); // Skip over the remaining newline.
    } while (again == 'Y' || again == 'y');

    // Close the file.
    people.close();
    return 0;
}
```

## 程序 12-15（续）

```
Program Output with Example Input Shown in Bold
Enter the following data about a person:
Name: Charlie Baxter [Enter]
Age: 42 [Enter]
Address line 1: 67 Kennedy Blvd. [Enter]
Address line 2: Perth, SC 38754 [Enter]
Phone: (803)555-1234 [Enter]
Do you want to enter another record? Y [Enter]
Enter the following data about a person:
Name: Merideth Murney [Enter]
Age: 22 [Enter]
Address line 1: 487 Lindsay Lane [Enter]
Address line 2: Hazlewood, NC 28737 [Enter]
Phone: (820)555-9999 [Enter]
Do you want to enter another record? N [Enter]
```

程序 12-15 允许你通过填充 person 变量的成员来构建文件，然后将变量写入文件。程序 12-16 打开文件并将每条记录读入 person 变量，然后在屏幕上显示数据。

## 程序 12-16

```
// This program uses a structure variable to read a record from a file.
#include <iostream>
#include <fstream>
using namespace std;

const int NAME_SIZE = 51, ADDR_SIZE = 51, PHONE_SIZE = 14;

// Declare a structure for the record.
struct Info
{
   char name[NAME_SIZE];
   int age;
   char address1[ADDR_SIZE];
   char address2[ADDR_SIZE];
   char phone[PHONE_SIZE];
};

int main()
{
   Info person; // To hold info about a person
   char again; // To hold Y or N
   fstream people; // File stream object

   // Open the file for input in binary mode.
   people.open("people.dat", ios::in | ios::binary);

   // Test for errors.
   if (!people)
   {
       cout << "Error opening file. Program aborting.\n";
       return 0;
   }

   cout << "Here are the people in the file:\n\n";
   // Read the first record from the file.
   people.read(reinterpret_cast<char *>(&person),
               sizeof(person));
   // While not at the end of the file, display
   // the records.
   while (!people.eof())
   {
       // Display the record.
       cout << "Name: ";
       cout << person.name << endl;
       cout << "Age: ";
       cout << person.age << endl;
       cout << "Address line 1: ";
       cout << person.address1 << endl;
       cout << "Address line 2: ";
       cout << person.address2 << endl;
       cout << "Phone: ";
       cout << person.phone << endl;

       // Wait for the user to press the Enter key.
       cout << "\nPress the Enter key to see the next record.\n";
       cin.get(again);

       // Read the next record from the file.
       people.read(reinterpret_cast<char *>(&person),
                   sizeof(person));
   }

   cout << "That's all the data in the file!\n";
   people.close();
   return 0;
}
```

### 程序输出（使用程序 12-15 创建的同一文件作为输入）

文件中的人员如下：

姓名：Charlie Baxter
年龄：42
地址行 1：67 Kennedy Blvd.
地址行 2：Perth, SC 38754
电话：(803)555-1234

（程序输出继续）

## 程序 12-16（续）

```
Press the Enter key to see the next record.
Name: Merideth Murney
Age: 22
Address line 1: 487 Lindsay Lane
Address line 2: Hazlewood, NC 28737
Phone: (820)555-9999

Press the Enter key to see the next record.
That's all the data in the file!
```

## 12.9 随机访问文件

> 概念：随机访问是指非顺序地访问文件中的数据。

本章迄今为止创建的所有程序都执行了*顺序文件访问*。打开文件时，读取和/或写入的位置位于文件的开头（除非使用了`ios::app`模式，该模式会导致数据写入文件末尾）。如果文件以输出方式打开，字节会一个接一个地写入。如果文件以输入方式打开，数据将从第一个字节开始读取。随着读取或写入的继续，文件流对象的读/写位置会顺序地推进文件内容。

顺序文件访问的问题在于，要读取文件中的特定字节，必须先读取其前面的所有字节。例如，如果程序需要文件中第 100 个字节存储的数据，则必须先读取前 99 个字节才能到达它。如果你曾经使用过磁带播放器，你就理解顺序访问。要收听磁带末尾的歌曲，你必须先收听前面的所有歌曲，或者快进跳过它们。无法立即跳转到那首特定的歌曲。

尽管顺序文件访问在许多情况下很有用，但它会极大地减慢程序速度。如果文件非常大，定位深埋在其中的数据可能需要很长时间。或者，C++允许程序执行*随机文件访问*。在随机文件访问中，程序可以立即跳转到文件中的任何字节，而无需先读取前面的字节。顺序文件访问与随机文件访问的区别，就像磁带与光盘的区别。收听 CD 时，无需收听或快进跳过不想要的歌曲。你只需跳转到想要收听的曲目即可。图 12-8 对此进行了说明。

### 图 12-8

![](img/8a6f7d0a364160fcfe3be8e8f9c9c10b_710_0.png)

### seekp 和 seekg 成员函数

文件流对象有两个用于将读/写位置移动到文件中任何字节的成员函数。它们是`seekp`和`seekg`。`seekp`函数用于以输出方式打开的文件，而`seekg`用于以输入方式打开的文件。（如果你记得“p”代表“put”，“g”代表“get”，这很合理。seekp 用于你向其中写入数据的文件，seekg 用于你从中读取数据的文件。）

seekp 的用法示例如下：

```
file.seekp(20L, ios::beg);
```

第一个参数是一个长整数，表示文件中的偏移量。这是你希望移动到的字节编号。在此示例中，使用了 20L。（请记住，L 后缀强制编译器将该数视为长整数。）该语句将文件的写入位置移动到第 20 个字节。（所有编号从 0 开始，因此第 20 个字节实际上是第 21 个字节。）

第二个参数称为模式，用于指定偏移量的计算起点。标志 ios::beg 表示偏移量从文件开头计算。或者，偏移量可以从文件末尾或文件中的当前位置计算。表 12-7 列出了所有三种随机访问模式的标志。

### 表 12-7

| 模式标志 | 说明 |
|---|---|
| ios::beg | 偏移量从文件开头计算。 |
| ios::end | 偏移量从文件末尾计算。 |
| ios::cur | 偏移量从当前位置计算。 |

表 12-8 展示了使用各种模式标志的 seekp 和 seekg 示例。

请注意，表 12-8 中的一些示例使用了负偏移量。负偏移量会导致读取或写入位置在文件中向后移动，而正偏移量会导致向前移动。

假设文件 letters.txt 包含以下数据：

```
abcdefghijklmnopqrstuvwxyz
```

程序 12-17 使用 seekg 函数在文件中跳转到不同位置，每次停止后检索一个字符。

