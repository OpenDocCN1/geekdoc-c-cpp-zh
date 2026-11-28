

- 21. A) 10 B) 0 C) 9 D) 40

- 23. A) 3 B) 0

- 25. 数组的起始地址

- 27. A) 8 B) 10 C) 80 D) sales[7][9] = 3.52;

- 29.
```
Car forSale[35] = { Car("Ford", "Taurus", 2006, 21000),
     Car("Honda", "Accord", 2004, 11000),
     Car("Jeep", "Wrangler",2007, 24000) };
```

- 31.
```
for (int index = 0; index < 25; index++)
    array2[index] = array1[index];
```

- 33.
```
int id[10];
double grossPay[10];
for (int emp = 0; emp < 10; emp++)
    cout << id[emp] << " " << grossPay[emp] << endl;
```

- 35.
```
struct PopStruct
{ string name;
  long population;
};
PopStruct country[12];
ifstream dataIn;
dataIn.open("pop.dat");
for (int index = 0; index < 12; index++)
{ getline(dataIn, country[index].name);
  dataIn >> country[index].population;
  dataIn.ignore();
}
dataIn.close();
```

- 37. A) 大小说明符不能是变量。
  B) 大小说明符不能为负数。
  C) 初始化列表必须用大括号括起来。

- 39. A) 参数应声明为 int nums []。
  B) 参数必须指定列数，而不是行数。
  此外，还需要第二个参数来指定行数。

## 第 9 章

- 1. 线性的

- 3. 线性的

- 5. N/2

- 7. 第一个

- 9. 1/8

- 11. 升序的

- 13. 一个

- 15. 上一趟没有发生数字交换

- 17. 冒泡排序通常需要进行许多数据交换才能将值放置到其正确位置。选择排序确定哪个值属于当前正在用正确排序的下一个值填充的位置，然后将该值直接放置在那里。

| 数组大小 -> | 50 个元素 | 500 个元素 | 10,000 个元素 | 100,000 个元素 | 10,000,000 个元素 |
|---|---|---|---|---|---|
| 线性查找（平均比较次数） | 25 | 250 | 5,000 | 50,000 | 5,000,000 |
| 线性查找（最大比较次数） | 50 | 500 | 10,000 | 100,000 | 10,000,000 |
| 二分查找（最大比较次数） | 6 | 9 | 14 | 17 | 24 |

- 21. A) 将所需 ID 直接映射到数组位置，如下所示：
`index = desiredID -101`

B) 从数组最后一个元素开始进行线性查找，向后查找，直到找到该项或遇到较小的 ID（这意味着所需 ID 不在数组中）。以下是伪代码：

```
index = 299    // start at the last element
position = -1
found = false
While index >= 0 and array[index].customerID >= desiredID
    and not found
    If array[index].customerID = desiredID
        found = true
        position = index
    End If
    Decrement index
End While
Return position
```

## 第 10 章

- 1. 地址

- 3. 指针

- 5. 指针

- 7. new

- 9. null

- 11. new

- 13. 将 *iptr 发送到 cout 将显示 7。将 iptr 发送到 cout 将显示 x 的地址。

- 15. 可以使用 ++ 和 -- 对指针进行递增或递减，可以向指针添加整数，也可以从指针减去整数。

- 17. 8

- 19. 如果 new 无法分配请求的内存量，它会抛出 bad_alloc 异常。在使用旧编译器编译的程序中，new 返回值 0。

- 21. delete 用于释放由 new 分配的内存。

- 23. const int *p;

- 25. change(&i);

```
void exchange(int *p, int *q)
{
    int temp = *p;
    *p = *q;
    *q = temp;
}
```

- A) 30

- B) 30

- C) 0

- D) 0

- E) 20

- F) 10

- G) 10

- H) 20

## 第 11 章

- 1. static

- 3. static

- 5. friend

- 7. 成员逐个赋值

- 9. this

- 11. 后缀递增（或递减）

- 13. has-a

- 15. 拷贝构造函数

- 重载的 = 运算符

- 重载的 = 运算符

- 拷贝构造函数

- 17. 在函数原型中放置 static 关键字。对函数的调用是通过使用作用域解析运算符将函数名与类名连接来执行的。

- 19. 在对象组合中，一个对象嵌套在另一个对象内部，从而创建 has-a 关系。当一个类是另一个类的友元时，没有嵌套。如果类 A 是类 B 的友元，则 A 的成员函数可以访问 B 的所有成员，包括私有成员。

- 21. 如果指针成员用于引用动态分配的内存，成员逐个赋值操作只会复制指针的内容，而不会复制指针引用的内存部分。这意味着两个对象将指向内存中同一地址的指针同时存在。如果任一对象操作这块内存，更改将对两个对象都显示。此外，如果任一对象释放内存，它将不再对任一对象包含有效信息。

- 23. 如果按值将对象传递给拷贝构造函数，则在将其传递给拷贝构造函数之前，必须先创建实参的副本。但随后创建副本将需要调用拷贝构造函数，而原始实参按值传递。此过程将无限期继续下去。

```
25. Dollars Dollars::operator++(); // Prefix
Dollars Dollars::operator++(int); // Postfix
```

```
27. ostream &operator<<(ostream &strm, Length obj);
```

- 29. 重载运算符提供了一种更直观的操作对象的方式，类似于操作原始数据类型的方式。

- 31. 成员

- 33. Pet

- 35. private

- 37. 不可访问，private，private

- 39. 不可访问，protected，public

- 41. 最后

- 43. A) 类声明的第一行应为
class Car : public Vehicle

此外，类声明应以分号结束。

B) 类声明的第一行应为
class Truck : public Vehicle

## 第 12 章

- 1. C 字符串

- 3. 字符串字面量

- 5. 空终止符

- 7. ostringstream

- 9. 连接

- 11. strcpy

- 13. strcmp

- 15. atoi

- 17. atof

- 19. ```cpp
char lastChar(const char *str)
{ //go to null terminator at end
while (*str != 0)
str++;
//back up to last character
str--;
return *str;
}
```

- 21. h

- 23. 9

- 25. 大多数编译器将打印 “not equal”。某些编译器只存储每个字符串字面量的一份副本：此类编译器将打印 “equal”，因为所有 “a” 的副本都将存储在同一地址。

- 27. 磨损

- 29. A) 这可能是一个逻辑错误，因为不应使用 == 运算符比较 C 字符串。
  B) atoi 将字符串转换为整数，而不是将整数转换为字符串。
  C) 编译器不会在 string1 中分配足够的空间来容纳两个字符串。
  D) strcmp 比较 C 字符串，而不是字符。

## 第 13 章

- 1. 文件名

- 3. 关闭

- 5. ifstream, ofstream, fstream

- 7. ifstream

- 9. ofstream people("people.dat");

- 11. fstream places("places.dat");

- 13. pets.open("pets.dat", ios::in);
     fstream pets("pets.dat", ios::in);

- 15. null 或 0

- 17. cout

- 19. getline

- 21. put

- 23. 文本，ASCII 文本

- 25. 结构体

- 27. read

- 29. 顺序的

- 31. seekg

- 33. tellg

- 35. ios::beg

- 37. ios::cur

- 39. 以二进制模式打开文件，定位到末尾，然后调用 tellg 来确定最后一个字节的位置：

```
ifstream inFile(fileName, ios::binary);
inFile.seekg(0L, ios::end);
long len = inFile.tellg();
```

- 41. 以二进制模式打开两个文件，第一个文件用于输入，第二个文件用于输出。定位到第一个文件的末尾，然后在第一个文件中不断向后回退，同时向第二个文件写入。

```
fstream inFile(filename, ios::in | ios::binary);
fstream outFile(file2name, ios::out | ios::binary);
char ch;
// seek to end of source file
// and then position just before that last
// character
inFile.seekg(0L, ios::end);
inFile.seekg(-1, ios::cur);
while (true)
{
    // we are positioned before a character we need to read
    inFile.get(ch);
    outFile.put(ch);
    // back up two characters to skip the character just read
    // and go to the character before it.
    inFile.seekg(-2, ios::cur);
    if (inFile.fail())
        break;
}
```

- 43. A) 文件应打开为
`fstream file("info.dat", ios::in | ios::out);`
或
`fstream file;`
`file.open("info.dat", ios::in | ios::out);`

B) 不应与 ofstream 对象一起指定 ios::in。此外，if 语句应读为
`if (!File)`

C) 必须使用 fstream 对象指定文件访问标志。

D) 不应向以输入方式打开的文件写入。此外，<< 运算符不应用于二进制文件。

E) while 语句应读为
`while(!dataFile.eof())`

F) 接受单个参数的输入流成员函数 get 需要一个单字符参数。有一个读取字符串的 get 版本，但应避免使用该函数。如果需要读取字符串，请使用全局 getline 函数。

G) 接受单个参数的 get 成员函数不能用于读取字符串：它只能读取单个字符。

H) 文件访问标志应为 ios::in。此外，put 成员函数不能用于写入字符串。

I) 文件访问标志应为 ios::out。此外，最后一行应读为
`dataFile.write(&dt, sizeof(date));`

J) 不应使用 seekp 成员函数，因为文件是以输入方式打开的。

