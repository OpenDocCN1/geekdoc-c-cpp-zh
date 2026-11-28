

## 程序 13-12

```cpp
1 //This program demonstrates the use of a structure variable
2 //to store a record of information to a file.
3 #include <iostream>
4 #include <fstream>
5 #include <cstring>
6 #include <cctype> // for toupper
7 using namespace std;
8
9 const int NAME_SIZE = 51, ADDR_SIZE = 51, PHONE_SIZE = 14;
10 struct Info
11 {
12 char name[NAME_SIZE];
13 int age;
14 char address1[ADDR_SIZE];
15 char address2[ADDR_SIZE];
16 char phone[PHONE_SIZE];
17 };
18
19 int main() {
20 Info person; // Store information about a person
21 char response; // User response
22
23 string input; // Used to read strings
24
25 // Create file object and open file
26 fstream people("people.dat", ios::out | ios::binary);
27 if (!people)
28 {
29 cout << "Error opening file. Program aborting.\n";
30 return 0;
31 }
32
33 // Keep getting information from user and writing it
34 // to the file in binary mode
35 do
36 {
37 cout << "Enter person information:\n";
38 cout << "Name: ";
39 getline(cin, input);
40 strcpy(person.name, input.c_str());
41 cout << "Age: ";
42 cin >> person.age;
43 cin.ignore(); // Skip over remaining newline
44 cout << "Address line 1: ";
45 getline(cin, input);
46 strcpy(person.address1, input.c_str());
47 cout << "Address line 2: ";
48 getline(cin, input);
49 strcpy(person.address2, input.c_str());
50 cout << "Phone: ";
51 getline(cin, input);
52 strcpy(person.phone, input.c_str());
53 people.write(reinterpret_cast<char *>(&person),
54 sizeof(person));
55 cout << "Do you want to enter another record? ";
56 cin >> response;
57 cin.ignore();
58 } while (toupper(response) == 'Y');
59
60 // Close file
61 people.close();
62 return 0;
63 }
```

### 程序屏幕输出（示例输入以粗体显示）

Enter person information:
Name: Charlie Baxter[Enter]
Age: 42[Enter]
Address line 1: 67 Kennedy Bvd.[Enter]
Address line 2: Perth, SC 38754[Enter]
Phone: (803)555-1234[Enter]
Do you want to enter another record? Y[Enter]
Enter person information:
Name: Merideth Murney[Enter]
Age: 22[Enter]
Address line 1: 487 Lindsay Lane[Enter]
Address line 2: Hazelwood, NC 28737[Enter]
Phone: (704)453-9999[Enter]
Do you want to enter another record? N[Enter]

## 程序 13-13

```cpp
1 // This program demonstrates the use of a structure
2 // variable to read a record of information from a file.
3 #include <iostream>
4 #include <fstream>
5 using namespace std;
6
7 const int NAME_SIZE = 51, ADDR_SIZE = 51, PHONE_SIZE = 14;
8 struct Info
9 {
10     char name[NAME_SIZE];
11     int age;
12     char address1[ADDR_SIZE];
13     char address2[ADDR_SIZE];
14     char phone[PHONE_SIZE];
15 };
16
17 int main()
18 {
19   Info person; // Store person information
20   char response; // User response
21
22   // Create file object and open file for binary reading
23   fstream people("people.dat", ios::in | ios::binary);
24   if (!people)
25   {
26      cout << "Error opening file. Program aborting.\n";
27      return 0;
28   }
29
30   // Label the output
31   cout << "Here are the people in the file:\n\n";
32
33   // Read one structure at a time and echo to screen
34   people.read(reinterpret_cast<char *>(&person),
35             sizeof(person));
36   while (!people.eof())
37   {
38      cout << "Name: ";
39      cout << person.name << endl;
40      cout << "Age: ";
41      cout << person.age << endl;
42      cout << "Address line 1: ";
43      cout << person.address1 << endl;
44      cout << "Address line 2: ";
45      cout << person.address2 << endl;
46      cout << "Phone: ";
47      cout << person.phone << endl;
48      cout << "\nStrike any key to see the next record.\n";
49      cin.get(response);
50      people.read(reinterpret_cast<char *>(&person),
51             sizeof(person));
52   }
53   cout << "That's all the information in the file!\n";
54   people.close();
55   return 0;
56 }
```

### 程序屏幕输出（使用程序 13-12 创建的同一文件作为输入）

Here are the people in the file:

Name: Charlie Baxter
Age: 42
Address line 1: 67 Kennedy Bvd.
Address line 2: Perth, SC 38754
Phone: (803) 555-1234

Strike any key to see the next record.
Name: Merideth Murney
Age: 22
Address line 1: 487 Lindsay Lane
Address line 2: Hazelwood, NC 28737
Phone: (704)453-9999

Strike any key to see the next record.
That's all the information in the file!

> **注意：** 包含指针的结构无法使用本节的技术正确地存储到磁盘。这是因为，如果在程序后续运行时将结构读入内存，则无法保证所有程序变量都位于相同的内存位置。由于 string 类对象包含隐式指针，因此它们不能成为必须存储的结构的一部分。

## 检查点

- 13.21 编写一个短程序，打开两个文件 data1.txt 和 data2.txt，然后创建第三个文件 data3.txt，该文件由 data1.txt 中的所有字符后跟 data2.txt 中的所有字符组成。
- 13.22 数字 479 将如何存储在文本文件中？（显示字符和 ASCII 代码表示。）
- 13.23 描述 write 成员函数与 << 运算符之间的区别。
- 13.24 write 成员函数所需的两个参数的用途是什么？
- 13.25 read 成员函数所需的两个参数的用途是什么？
- 13.26 描述字段与记录之间的关系。
- 13.27 假设程序中存在以下结构声明、变量和文件流对象定义：

```cpp
const int NAME_SIZE = 51;
struct Data
{
   char customer[NAME_SIZE];
   int num;
   double balance;
};
Data cust;
fstream file("stuff", ios::out | ios::binary);
```

编写一条使用 write 成员函数将 cust 的内容存储到文件中的语句。

## 13.6 随机访问文件

CONCEPT: 随机访问是指非顺序地访问文件中的信息。

本章迄今为止创建的所有程序都执行了顺序文件访问。打开文件时，读取和/或写入将发生的位置位于文件的开头（除非使用 ios::app 模式，该模式会导致数据写入文件末尾）。如果以输出方式打开文件，字节会一个接一个地写入。如果以输入方式打开文件，数据将从第一个字节开始读取。随着读取或写入的继续，文件流对象的读/写位置会顺序地推进文件内容。

顺序文件访问的问题是，为了从文件中读取特定字节，必须先读取其前面的所有字节。例如，如果程序需要存储在文件第 100 字节的信息，则必须先读取前 99 个字节才能到达它。如果你曾在磁带上搜索过歌曲，你就理解顺序访问。要找到一首歌，你必须先听完之前的所有歌曲，或者快进跳过它们。无法立即跳转到那首特定的歌曲。

虽然顺序文件访问在许多情况下很有用，但它会极大地减慢程序速度。如果文件非常大，定位深埋其中的信息可能需要很长时间。或者，C++ 允许程序执行随机文件访问。在随机文件访问中，程序可以立即跳转到文件中的任何字节，而无需先读取前面的字节。顺序文件访问与随机文件访问的区别，就像磁带与光盘的区别。听 CD 时，无需听完或快进跳过不想要的歌曲。你只需跳转到想要听的曲目即可。如图 13-4 所示。

### 图 13-4

![](img/34e6087a6b084e502c9233c5b61bc3ee_896_0.png)

### seekp 和 seekg 成员函数

文件流对象有两个用于将读/写位置移动到文件中任何字节的成员函数。它们是 seekp 和 seekg。seekp 函数用于以输出方式打开的文件，seekg 用于以输入方式打开的文件。（如果你记得“p”代表“put”，“g”代表“get”，这很合理。seekp 用于你向其中写入信息的文件，seekg 用于你从中获取信息的文件。）

