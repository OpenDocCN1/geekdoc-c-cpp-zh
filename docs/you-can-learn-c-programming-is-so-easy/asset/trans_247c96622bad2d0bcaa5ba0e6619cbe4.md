

if (myfile.is_open())
{
  myfile << "This is a line.\n";
  myfile << "This is another line.\n";
  myfile.close();
}
else cout << "Unable to open file";
return 0;
}

从文件输入数据也可以以与 cin 相同的方式进行：

```
[file example.txt]
This is a line.
This is another line.
```

## C++ 语言教程

```
// reading a text file
#include <iostream>
#include <fstream>
#include <string>
using namespace std;
int main () {
string line;
ifstream myfile ("example.txt");
if (myfile.is_open())
{
while (! myfile.eof() )
{
getline (myfile,line);
cout << line << endl;
}
myfile.close();
}
else cout << "Unable to open file";
return 0;
}
```

这是一行。
这是另一行。

最后这个示例读取文本文件并将其内容打印到屏幕上。

请注意，我们使用了一个名为 eof() 的新成员函数，当到达文件末尾时它返回 true。我们创建了一个 while 循环，当 myfile.eof() 确实变为 true 时（即，到达文件末尾）该循环结束。

## 检查状态标志

除了 eof()（用于检查是否到达文件末尾）之外，还有其他成员函数可用于检查流的状态（它们都返回一个 bool 值）：

bad()

如果读取或写入操作失败，则返回 true。例如，当我们尝试写入一个未打开用于写入的文件，或者尝试写入的设备没有剩余空间时。

fail()

在 bad() 返回 true 的相同情况下返回 true，但也在发生格式错误时返回 true，例如当我们尝试读取整数时却提取了一个字母字符。

eof()

如果一个打开用于读取的文件已到达末尾，则返回 true。

good()

这是最通用的状态标志：在调用前面任何一个函数会返回 true 的情况下，它返回 false。

为了重置由我们刚才看到的这些成员函数检查的状态标志，我们可以使用成员函数 clear()，它不带任何参数。

## 获取和放置流指针

所有 i/o 流对象至少有一个内部流指针：

ifstream（与 istream 类似）有一个称为获取指针的指针，它指向下一次输入操作中要读取的元素。

## C++ 语言教程

ofstream（与 ostream 类似）有一个称为放置指针的指针，它指向下一个元素要写入的位置。

最后，fstream 从 iostream（本身又派生自 istream 和 ostream）继承了获取指针和放置指针。

这些指向流中读取或写入位置的内部流指针可以使用以下成员函数进行操作：

## tellg() 和 tellp()

这两个成员函数不带参数，并返回成员类型 pos_type 的值，这是一个整数数据类型，表示获取流指针（在 tellg 的情况下）或放置流指针（在 tellp 的情况下）的当前位置。

## seekg() 和 seekp()

这些函数允许我们更改获取和放置流指针的位置。这两个函数都有两个不同原型的重载版本。第一个原型是：

```
seekg ( position );
seekp ( position );
```

使用此原型，流指针将更改为绝对位置 position（从文件开头开始计数）。此参数的类型与 tellg 和 tellp 函数返回的类型相同：成员类型 pos_type，它是一个整数值。

这些函数的另一个原型是：

```
seekg( offset, direction );
seekp( offset, direction );
```

使用此原型，获取或放置指针的位置将设置为相对于由参数 direction 确定的特定点的偏移量值。offset 是成员类型 off_type，也是一种整数类型。

而 direction 是 seekdir 类型，这是一个枚举类型（enum），用于确定 offset 计数的起始点，可以取以下任何值：

- ios::beg 从流的开头开始计算偏移量
- ios::cur 从流指针的当前位置开始计算偏移量
- ios::end 从流的末尾开始计算偏移量

下面的示例使用我们刚才看到的成员函数来获取文件的大小：

## C++ 语言教程

```
// obtaining file size
#include <iostream>
#include <fstream>
using namespace std;

int main () {
  long begin,end;
  ifstream myfile ("example.txt");
  begin = myfile.tellg();
  myfile.seekg (0, ios::end);
  end = myfile.tellg();
  myfile.close();
  cout << "size is: " << (end-begin) << " bytes.\n";
  return 0;
}
```

大小为：40 字节。

## 二进制文件

在二进制文件中，使用提取和插入运算符（<< 和 >>）以及像 getline 这样的函数来输入和输出数据并不高效，因为我们不需要格式化任何数据，而且数据可能不使用文本文件用于分隔元素的分隔代码（如空格、换行符等）。

文件流包含两个专门用于按顺序输入和输出二进制数据的成员函数：write 和 read。第一个（write）是 ostream 的成员函数，由 ofstream 继承。而 read 是 istream 的成员函数，由 ifstream 继承。fstream 类的对象同时拥有这两个成员。它们的原型是：

```
write ( memory_block, size );
read ( memory_block, size );
```

其中 memory_block 是“指向 char 的指针”（char*）类型，表示一个字节数组的地址，读取的数据元素存储在此数组中，或从中取出要写入的数据元素。size 参数是一个整数值，指定要从内存块读取或写入的字符数。

```
// reading a complete binary file
#include <iostream>
#include <fstream>
using namespace std;
ifstream::pos_type size;
char * memblock;
int main () {
  ifstream file ("example.bin", ios::in|ios::binary|ios::ate);
  if (file.is_open())
  {
    size = file.tellg();
    memblock = new char[size];
    file.seekg (0, ios::beg);
    file.read (memblock, size);
    file.close();
    cout << "the complete file content is in memory";
    delete[] memblock;
  }
  else cout << "Unable to open file";
  return 0;
}
```

在这个示例中，整个文件被读取并存储在一个内存块中。

让我们来看看这是如何完成的：

完整的文件内容在内存中

## C++ 语言教程

首先，使用 ios::ate 标志打开文件，这意味着获取指针将被定位在文件末尾。这样，当我们调用成员函数 tellg() 时，将直接获得文件的大小。请注意我们用于声明变量 size 的类型：

```
ifstream::pos_type size;
```

ifstream::pos_type 是一种特定类型，用于缓冲区和文件定位，是 file.tellg() 返回的类型。此类型定义为整数类型，因此我们可以对其执行与任何其他整数值相同的操作，并可以安全地将其转换为足够大以容纳文件大小的另一种整数类型。对于小于 2GB 的文件，我们可以使用 int：

```
int size;
size = (int) file.tellg();
```

一旦我们获得了文件的大小，我们就请求分配一个足够大的内存块来容纳整个文件：

```
memblock = new char[size];
```

紧接着，我们继续将获取指针设置在文件开头（请记住，我们是用此指针在末尾打开文件的），然后读取整个文件，最后关闭它：

```
file.seekg (0, ios::beg);
file.read (memblock, size);
file.close();
```

此时，我们可以对从文件中获得的数据进行操作。我们的程序只是宣布文件内容在内存中，然后终止。

## 缓冲区和同步

当我们操作文件流时，这些流与类型为 streambuf 的内部缓冲区相关联。这个缓冲区是一个内存块，充当流和物理文件之间的中介。例如，对于 ofstream，每次调用成员函数 put（写入单个字符）时，字符不会直接写入流关联的物理文件。相反，字符被插入到该流的中间缓冲区中。

当缓冲区被刷新时，其中包含的所有数据都被写入物理介质（如果是输出流）或简单地释放（如果是输入流）。这个过程称为同步，并在以下任何一种情况下发生：

- 关闭文件时：在关闭文件之前，所有尚未刷新的缓冲区都会被同步，所有待处理的数据都会被写入或读取到物理介质。
- 缓冲区已满时：缓冲区有一定大小。当缓冲区满时，它会自动同步。
- 显式地，使用操纵符：当在流上使用某些操纵符时，会发生显式同步。这些操纵符是：flush 和 endl。
- 显式地，使用成员函数 sync()：调用流的成员函数 sync()，它不带任何参数，会导致立即同步。如果流没有关联的缓冲区或发生故障，此函数返回等于 -1 的 int 值。否则（如果流缓冲区成功同步

