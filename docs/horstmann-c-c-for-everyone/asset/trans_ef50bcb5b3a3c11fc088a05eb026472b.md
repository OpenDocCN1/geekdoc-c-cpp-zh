

```
20 stream >> x;
21 return x;
22 }
23
24 /**
25 * Extracts the country and associated value from an input line.
26 * @param line a line containing a country name, followed by a number
27 * @param country the string for holding the country name
28 * @param value the variable for holding the associated value
29 * @return true if a line has been read, false at the end of the stream
30 */
31 void read_line(string line, string& country, double& value)
32 {
33 int i = 0; // Locate the start of the first digit
34 while (!isdigit(line[i])) { i++; }
35 int j = i; // Locate the end of the preceding word
36 while (isspace(line[j])) { j--; }
37 country = line.substr(0, j + 1); // Extract the country name
38 value = string_to_double(line.substr(j)); // Extract the number value
39 }
40
41 int main()
42 {
43 ifstream in1;
44 ifstream in2;
45 in1.open("worldpop.txt"); // Open input files
46 in2.open("worldarea.txt");
47
48 ofstream out;
49 out.open("world_pop_density.txt"); // Open output file
50 out << fixed << setprecision(2);
51
52 string line1;
53 string line2;
54
55 // Read lines from each file
56 while (getline(in1, line1) && getline(in2, line2))
57 {
58 string country;
59 double population;
60 double area;
61
62 // Split the lines into country and associated value
63 read_line(line1, country, population);
64 read_line(line2, country, area);
65
66 // Compute and print the population density
67 double density = 0;
68 if (area != 0) // Protect against division by zero
69 {
70 density = population * 1.0 / area;
71 }
72 out << setw(40) << left << country
73 << setw(15) << right << density << endl;
74 }
75 return 0;
76 }
```

## 已解示例 8.1 查找重复项

![](img/a735f9b626e35f219906b2e4385b73b7_399_0.png)

## 8.6 随机访问和二进制文件

在以下各节中，你将学习如何在文件中任意位置读写数据，以及如何编辑图像文件。

### 8.6.1 随机访问

你可以通过在读写操作前移动文件指针，来访问随机访问文件中的任何位置。

到目前为止，你都是一次读取文件中的一个项目，一次写入文件中的一个项目，而不向前或向后跳过。这种访问模式称为顺序访问。在许多应用程序中，我们希望在不先读取所有前面项目的情况下，访问文件中的特定项目。这种访问模式称为随机访问（见图3）。随机访问并没有什么“随机”的含义——这个术语的意思是，你可以读取和修改文件中任何位置存储的任何项目。

仅文件流支持随机访问；附加到键盘和终端的 cin 和 cout 流不支持。每个文件流都有两个特殊位置：读位置和写位置（见图4）。这些位置决定下一个字符被读取或写入的位置。

以下函数调用将读位置和写位置移动到给定值，该值从流的开头开始计数。

```
strm.seekg(position);
strm.seekp(position);
```

要确定读位置和写位置的当前值（从文件开头开始计数），请使用

```
position = strm.tellg();
position = strm.tellp();
```

### 8.6.2 二进制文件

许多文件，特别是包含图像和声音的文件，不以文本形式存储信息，而是以二进制数存储。这些数字表示为字节序列

![](img/a735f9b626e35f219906b2e4385b73b7_399_1.png)

图3 顺序访问和随机访问

![](img/a735f9b626e35f219906b2e4385b73b7_399_2.png)

图4 读位置和写位置

在正式晚宴上，食物是依序上菜的。在自助餐厅，你可以对所有食物项目进行“随机访问”。

![](img/a735f9b626e35f219906b2e4385b73b7_400_0.png)

字节，就像它们在计算机内存中一样。（每个字节是0到255之间的值。）在二进制格式中，浮点数始终占用8字节。我们将使用二进制文件格式来研究图像的随机访问。

我们需要介绍关于二进制文件的几个技术问题。要以读写方式打开二进制文件，请使用以下命令：

```
fstream strm;
strm.open(filename, ios::in | ios::out | ios::binary);
```

你使用以下调用读取一个字节：

```
int input = strm.get();
```

该调用返回0到255之间的值。要读取一个整数，读取四个字节 $b_0, b_1, b_2, b_3$ 并将它们组合为 $b_0 + b_1 \cdot 256 + b_2 \cdot 256^2 + b_3 \cdot 256^3$。我们将为这项任务提供一个辅助函数。

`>>` 运算符不能用于从二进制文件中读取数字。

### 8.6.3 处理图像文件

在本节中，你将学习如何编写一个用于编辑BMP格式图像文件的程序。与更常见的GIF、PNG和JPEG格式不同，BMP格式非常简单，因为它不使用数据压缩。因此，BMP文件非常大，你在实际中很少遇到它们。但是，图像编辑器可以将任何图像转换为BMP格式。

BMP格式有不同的版本；我们将只介绍最简单、最常见的一个，有时称为24位真彩色格式。在此格式中，每个像素表示为三个字节的序列，分别对应蓝色、绿色和红色值。例如，青色（蓝色和绿色的混合）是255 255 0，红色是0 0 255，中灰色是128 128 128。

| 位置 | 项目 |
|---|---|
| 2 | 此文件的大小（字节） |
| 10 | 图像数据的起始位置 |
| 18 | 图像宽度（像素） |
| 22 | 图像高度（像素） |

![](img/a735f9b626e35f219906b2e4385b73b7_401_0.png)

图5 24位真彩色图像的BMP文件格式

图像作为像素行的序列存储，从图像的最底行开始。每个像素行包含一系列蓝色/绿色/红色三元组。每行末尾会用额外的字节填充，使得行中的字节数能被4整除。（见图5。）例如，如果一行仅由三个像素组成：一个青色、一个红色和一个中灰色，则该行将编码为

```
255 255 0 0 0 255 128 128 128 x y z
```

其中x y z是填充字节，用于将行长度增加到12，即4的倍数。正是这些小细节，使得处理真实文件格式成为一种愉快的体验。

本节末尾的示例程序读取BMP文件的每个像素，并将其替换为其负片，将白色变为黑色，青色变为红色，等等。结果是一种负片图像，就像老式胶卷相机曾经产生的那样（见图6）。

![](img/a735f9b626e35f219906b2e4385b73b7_401_1.png)

图6 一幅图像及其负片

要试用此程序，请选取你喜欢的一张图像，使用图像编辑器将其转换为BMP格式（或使用本书代码文件中的queen-mary.bmp），然后运行程序并在图像编辑器中查看转换后的文件。练习P8.21和P8.22要求你产生更有趣的效果。

## ch08/imagemod.cpp

```
#include <iostream>
#include <fstream>
#include <cstdint>

using namespace std;

/**
 * Processes a pixel by forming the negative.
 * @param blue the blue value of the pixel
 * @param green the green value of the pixel
 * @param red the red value of the pixel
 */
void process(int& blue, int& green, int& red)
{
 blue = 255 - blue;
 green = 255 - green;
 red = 255 - red;
}

/**
 * Gets an integer from a binary stream.
 * @param stream the stream
 * @param offset the offset at which to read the integer
 * @return the integer starting at the given offset
 */
int get_int(ifstream& stream, int offset)
{
 stream.seekg(offset);
 int result = 0;
 int base = 1;
 for (int i = 0; i < 4; i++)
 {
 result = result + stream.get() * base;
 base = base * 256;
 }
 return result;
}

int main()
{
 cout << "Please enter the file name: ";
 string filename;
 cin >> filename;

 fstream stream;
 // Open as a binary file
 stream.open(filename.c_str(), ios::in | ios::out | ios::binary);

 int file_size = get_int(stream, 2); // Get the image dimensions
 int start = get_int(stream, 10);
 int width = get_int(stream, 18);
 int height = get_int(stream, 22);
```
