

### 程序 13-16（续）

```cpp
// Read the character at the given offset
file.seekg(offset, ios::beg);
file.get(ch);
cout << "Character read: " << ch << endl;
cout << "Do it again? ";
cin >> response;
} while (toupper(response) == 'Y');
file.close();
return 0;
}
```

### 程序输出（示例输入以粗体显示）

当前位于位置 0
输入从文件开头的偏移量：5[Enter]
读取的字符：f
再来一次？y[Enter]
当前位于位置 6
输入从文件开头的偏移量：0[Enter]
读取的字符：a
再来一次？y[Enter]
当前位于位置 1
输入从文件开头的偏移量：20[Enter]
读取的字符：u
再来一次？n[Enter]

## 13.7 以输入和输出方式打开文件

概念：您可以对 fstream 文件执行输入和输出操作，而无需关闭并重新打开它。

有时您需要更新文件中存储的数据。为此，您需要打开文件，将部分数据复制到内存中，对其进行修改，将数据写回文件，然后关闭文件。可以通过将 ios::in 和 ios::out 标志与 | 运算符结合，以同时用于输入和输出的方式打开文件：

```cpp
fstream file("data.dat", ios::in | ios::out)
```

相同的操作可以通过 open 成员函数完成：

```cpp
file.open("data.dat", ios::in | ios::out);
```

如果要向文件写入二进制数据，也可以指定 ios::binary 标志。示例如下：

```cpp
file.open("data.dat", ios::in | ios::out | ios::binary);
```

当同时使用 ios::in 和 ios::out 标志打开 fstream 文件时，文件的当前内容将被保留，读/写位置最初放置在文件开头。如果文件不存在，则会创建该文件（除非同时使用了 ios::nocreate）。

程序 13-17、13-18 和 13-19 演示了我们讨论过的许多技术。程序 13-17 建立了一个包含五个空白库存记录的文件。每个记录是一个结构，包含用于保存零件描述、库存数量和价格的成员。程序 13-18 在屏幕上显示文件的内容。程序 13-19 以输入和输出模式打开文件，并允许用户更改特定记录的内容。

### 程序 13-17

```cpp
// This program sets up a file of blank inventory records.
#include <iostream>
#include <fstream>
using namespace std;

const int DESC_SIZE = 31, NUM_RECORDS = 5;
// Declaration of Invtry structure.
struct Invtry
{
   char desc[DESC_SIZE];
   int qty;
   double price;
};

int main()
{
   // Variables needed to write the file
   Invtry record = { "", 0, 0.0 };

   // Create file object and open file
   fstream inventory("invtry.dat", ios::out | ios::binary);
   if (!inventory)
   {
      cout << "Error opening file.";
      return 0;
   }

   // Now write the blank records
   for (int count = 0; count < NUM_RECORDS; count++)
   {
      cout << "Now writing record " << count << endl;
      inventory.write(reinterpret_cast<char *>(&record),
                     sizeof(record));
   }

   // Close the file
   inventory.close();
   return 0;
}
```

### 程序 13-17（续）

### 程序屏幕输出

```
Now writing record 0
Now writing record 1
Now writing record 2
Now writing record 3
Now writing record 4
```

程序 13-18 仅在屏幕上显示库存文件的内容。它可用于验证程序 13-17 是否成功创建了空白记录，以及程序 13-19 是否正确修改了指定的记录。

### 程序 13-18

```cpp
1 // This program displays the contents of the inventory file.
2 #include <iostream>
3 #include <fstream>
4 using namespace std;
5
6 const int DESC_SIZE = 31;
7
8 // Declaration of Invtry structure
9 struct Invtry
10 {
11 char desc[DESC_SIZE];
12 int qty;
13 double price;
14 };
15
16 int main()
17 {
18 // Buffer used for reading
19 Invtry record;
20
21 // Create and open the file for reading
22 fstream inventory("invtry.dat", ios::in | ios::binary);
23 if (!inventory)
24 {
25 cout << "Error in opening the file.";
26 return 0;
27 }
28
29 // Now read and display the records
30 inventory.read(reinterpret_cast<char *>(&record),
31 sizeof(record));
32 while (!inventory.eof())
33 {
34 cout << "Description: ";
35 cout << record.desc << endl;
```

### 程序 13-18（续）

```cpp
36      cout << "Quantity: ";
37      cout << record.qty << endl;
38      cout << "Price: ";
39      cout << record.price << endl << endl;
40      inventory.read(reinterpret_cast<char *>(&record),
41                     sizeof(record));
42   }
43   inventory.close();
44   return 0;
45 }
```

如果在程序 13-17 建立空白记录文件后立即运行程序 13-18，则屏幕输出如下。

### 程序屏幕输出

描述：
数量：0
价格：0.0

描述：
数量：0
价格：0.0

描述：
数量：0
价格：0.0

描述：
数量：0
价格：0.0

描述：
数量：0
价格：0.0

程序 13-19 允许用户更改库存文件中单个记录的内容。

### 程序 13-19

```cpp
1 // This program allows the user to edit a specific
2 // record in the inventory file.
3 #include <iostream>
4 #include <fstream>
5 using namespace std;
6
7 const int DESC_SIZE = 31;
8 // Declaration of Invtry structure
9 struct Invtry
10 {
```

### 程序 13-19（续）

```cpp
char desc[DESC_SIZE];
int qty;
double price;
};

int main()
{
// Variables needed to read the file
Invtry record;
long recNum;

// Open the file
fstream inventory("invtry.dat", ios::in | ios::out |
ios::binary);
if (!inventory)
{
cout << "Error opening file.";
return 0;
}

// Move to the desired record and read it into record
cout << "Which record do you want to edit?";
cin >> recNum;
inventory.seekg(recNum * sizeof(record), ios::beg);
inventory.read(reinterpret_cast<char *>(&record),
sizeof(record));

// Get new data from user and edit in-memory record
cout << "Description: ";
cout << record.desc << endl;
cout << "Quantity: ";
cout << record.qty << endl;
cout << "Price: ";
cout << record.price << endl;
cout << "Enter the new data:\n";
cout << "Description: ";
cin.ignore();
cin.getline(record.desc, DESC_SIZE);
cout << "Quantity: ";
cin >> record.qty;
cout << "Price: ";
cin >> record.price;

// Move to the right place in file and write the record
inventory.seekp(recNum * sizeof(record), ios::beg);
inventory.write(reinterpret_cast<char *>(&record),
sizeof(record));

// Close the file
inventory.close();
return 0;
}
```

### 程序 13-19（续）

```
Program Screen Output with Example Input Shown in Bold
Which record do you want to edit? 2[Enter]
Description:
Quantity: 0
Price: 0.0
Enter the new data:
Description: Wrench[Enter]
Quantity: 10[Enter]
Price: 4.67[Enter]
```

## 检查点

- 13.28 描述 `seekg` 和 `seekp` 函数之间的区别。
- 13.29 描述 `tellg` 和 `tellp` 函数之间的区别。
- 13.30 描述以下文件访问标志的含义。
  - `ios::beg`
  - `ios::end`
  - `ios::cur`
- 13.31 文件中第一个字节的编号是多少？
- 13.32 简要描述以下每条语句的作用。
  - `file.seekp(100L, ios::beg);`
  - `file.seekp(-10L, ios::end);`
  - `file.seekg(-25L, ios::cur);`
  - `file.seekg(30L, ios::cur);`
- 13.33 描述以下每条语句导致文件以何种模式打开。
  - `file.open("info.dat", ios::in | ios::out);`
  - `file.open("info.dat", ios::in | ios::app);`
  - `file.open("info.dat", ios::in | ios::out | ios::ate);`
  - `file.open("info.dat", ios::in | ios::out | ios::binary);`

## 13.8 在线友谊连接案例研究：对象序列化

在线友谊连接是一项在线服务，帮助人们相遇并结交新朋友。想要加入俱乐部并使用其服务的人需要填写注册表，说明自己的姓名、年龄、联系信息、性别、爱好、个人兴趣以及其他相关个人信息。他们还需指定在新朋友身上寻找的品质。如果提交的个人信息表明两人匹配度高，该服务会尝试将两人联系在一起。

