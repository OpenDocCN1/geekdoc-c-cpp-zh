

```
{
   for(int k = 0; coordArray[k].X != -1; k++)
   {
      push_back(coordArray[k]);
   }
}
```

例如，从 (0, 0) 到 (3, 3) 的线段将由以下代码表示

```
ImageMap line;
COORD lineCoords[] = {{0,0}, {1,1}, {2,2}, {3,3}, {-1,-1}};
line.add(lineCoords);
```

以这种方式初始化坐标数组并将其添加到图像映射中非常方便，相比于使用 push_back 逐个将坐标添加到图像映射中的替代方案，这是巨大的改进：

```
ImageMap line;
COORD pos;
pos.X = 0;
pos.Y = 0;
line.push_back(pos);
pos.X = 1;
pos.Y = 1;
line.push_back(pos);
// Rest of the code is omitted
```

在初始化 lineCoords 数组时，围绕单个 COORD 对象的花括号 { } 插入起来很麻烦，尤其是当数组包含大量元素时。因此，我们将考虑一种用于初始化图像映射的替代表示法。该替代方案将允许我们使用短整数数组来初始化坐标数组。

两个短整数的数组和一个 COORD 对象都由两个短整数组成，C++ 编译器以相同的方式在内存中存储两者。一旦存储在内存中，5 个 COORD 对象的数组与 10 个短整数的数组无法区分。如果我们写

```
short int lineShorts[] = {0, 0, 1, 1, 2, 2, 3, 3, -1, -1};
```

那么数组 lineShorts 在内存中存储的方式上与 lineCoords 无法区分。我们可以利用这一事实来寻找一种初始化图像映射的替代方法，该方法不需要那么多花括号。我们向 ImageMap 添加第二个 add 成员函数，该函数以 short int 数组作为参数。新的 add 函数使用强制类型转换将其参数转换为 COORD 数组，然后调用第一个 add 函数。

```
void add(short *coordAsShorts)
{
   COORD *pCoord = reinterpret_cast<COORD *>(coordAsShorts);
   add(pCoord);
}
```

要理解这段代码为什么有效，请记住，成员函数 add(COORD arr[]) 所期望的 COORD 数组与指向 COORD 的指针具有相同的类型。

## 动画基础

### 图 17-17

![](img/34e6087a6b084e502c9233c5b61bc3ee_1086_0.png)

第一幅图像在某个位置短暂显示，然后被擦除。接着，第二幅图像在第一个位置右侧稍微偏移的地方短暂显示，然后被擦除。通过按从左到右的顺序在一系列位置上依次显示和擦除一系列图像，我们获得了一个人在奔跑的视觉效果。

### 实现细节

一旦创建了 ImageMap 对象，程序员就可以使用其 add 方法来逐步构建构成图形的坐标列表。从空图像映射开始，程序员可以初始化短整数数组来表示人体的不同部分。这样，手臂、腿部、躯干和其他身体部位可以被表示并添加到图像映射中，以形成完整人体的形状。另外两个方法，

```
void displayAt(char ch, int col, int row);
void displayAt(int col, int row);
```

可用于在给定位置显示图像映射的形状。这两个方法中的第一个指定用于形状轮廓和内部的填充字符。第二个是一个便捷方法——它调用第一个显示方法并将星号作为填充字符传递给它。最后，方法

```
void eraseAt(int col, int row);
```

用于在指定位置擦除图像映射的形状。ImageMap 类的完整实现以及使用它来实现图形动画的示例，将在随后的清单中展示。

### ImageMap.h 的内容

```
#include <iostream>
#include <list>
#include <windows.h>
using namespace std;

const HANDLE console = GetStdHandle(STD_OUTPUT_HANDLE);
7
8 class ImageMap:list<COORD>{
9
10 public:
11     // Add an array of coordinates to the image map
12     void add(COORD coordArray[]);
13     // Convenience method for adding an array of coordinates
14     void add(short *coordAsShorts);
15     // Display a given character at a specified position
16     void displayAt(char ch, int col, int row);
17     // Display an asterisk at a given position
18     void displayAt(int col, int row)
19     {
20         displayAt('*', col, row);
21     }
22     // Erase whatever character is at a given position
23     void eraseAt(int col, int row)
24     {
25         displayAt(' ', col, row);
26     }
27 };
```

### ImageMap.cpp 的内容

```
1 #include "ImageMap.h"
2
3 //************************************************************
4 // Adds an array of coordinates to the image map *
5 //************************************************************
6 void ImageMap::add(COORD coordArray[])
7 {
8     for(int k = 0; coordArray[k].X != -1; k++)
9     {
10        push_back(coordArray[k]);
11    }
12 }
13
14 //************************************************************
15 // Allows an array of shorts to be converted to *
16 // an array of COORD. That simplifies the *
17 // initialization process for an image *
18 //************************************************************
19 void ImageMap::add(short *coordAsShorts)
20 {
21     COORD *pCoord = reinterpret_cast<COORD *>(coordAsShorts);
22     add(pCoord);
23 }
24
25 //************************************************************
26 // Shows an image at a given position. The image is *
27 // is drawn using the character ch *
28 //************************************************************
29 void ImageMap::displayAt(char ch, int col, int row)
30 {
31     list<COORD>::iterator iter = this->begin();
32     for (; iter != this->end(); iter++)
33  {
34      COORD currentPos;
35      currentPos.Y = row + iter->Y;
36      currentPos.X = col + iter->X;
37      SetConsoleCursorPosition(console, currentPos);
38      cout << ch << endl;
39  }
40  }
```

### 程序 17-11

```
1 // This program illustrates animation using the
2 // ImageMap class.
3 #include "ImageMap.h"
4
5 int main()
6 {
7     // Figure 1 - a snapshot of a person running
8     ImageMap figure1;
9
10     // Set up the coordinates for the various body parts
11     // of the person in the first running position
12     short int lowerLeg1[] = { 1, 10, 2, 10, 3, 10, -1, -1};
13     short int thigh1[] = { 4, 9, 5, 8, 6, 7, 7, 6, -1, -1};
14     short int thigh2[] = { 6, 7, 7, 8, 8, 9, -1, -1};
15     short int lowerLeg2[] = {8, 10, 8, 11, -1, -1};
16     short int torso[] = { 8, 5, 9, 4, 10, 3, 11, 2, -1, -1};
17     short int upperArms[] = { 7, 2, 8, 3, 9,
18         4, 10, 5, 11, 6, -1, -1
19     };
20     short int foreArm1[] = { 12, 5, 13, 4, -1, -1};
21     short int foreArm2[] = {6, 3, 5, 4, -1, -1};
22     short int * figure1AllParts [ ] =
23     {
24         lowerLeg1, lowerLeg2, thigh1, thigh2, torso,
25         upperArms, foreArm1, foreArm2, 0
26     };
27     // Add the coordinates that make up the various body
28     // parts to the image map for the first running position
29     int k = 0;
30     for (int k = 0; figure1AllParts[k] != 0; k++)
31         figure1.add(figure1AllParts[k]);
32
33     // Figure 2- a snapshot of the person in a
34     // different running position
35     ImageMap figure2;
36     short int p2LowerLeg1[] = {1, 11, 2, 10, 3, 9, -1, -1};
37     short int p2thigh1[] = {3, 9, 3, 8, 3, 7, -1, -1};
38     short int p2thigh2[] = {4, 7, 5, 7, 6, 7, -1, -1};
39     short int p2LowerLeg2[] = {6, 8, 6, 9, -1, -1};
```

### 程序 17-11（续）

```
short int p2torso[] = {3, 6, 3, 5, 3, 4, 3, 3,
3, 2, 3, 1, -1, -1
};
short int p2UpperArms[] = {1, 3, 2, 3, 4, 3, 5, 3, -1, -1};
short int p2foreArm1[] = { 1, 4, 1, 5, -1, -1};
short int p2foreArm2[] = { 5, 2, 5, 1, -1, -1};
short int *figure2AllParts[] =
{
p2LowerLeg1, p2thigh1, p2thigh2, p2LowerLeg2,
p2torso, p2UpperArms, p2foreArm1, p2foreArm2, 0
};
for (int k = 0; figure2AllParts[k] != 0; k++)
figure2.add(figure2AllParts[k]);

// Figure 3- a snapshot of a person in
// yet another running position
ImageMap figure3;
short int p3torso[] = {4, 7, 4, 6, 4, 5, 4, 4,
4, 3, 4, 2, 4, 1, -1, -1
};
short int p3Thigh1[] = {5, 8, 6, 9, -1, -1};
short int p3Thigh2[] = {3, 8, 2, 9, -1, -1};
short int p3LowerLeg1[] = {6, 10, 6, 11, -1, -1};
short int p3LowerLeg2[] = {1, 8, 0, 7, -1, -1};
short int p3UpperArm1[] = {3, 4, 2, 5, -1, -1};
short int p3UpperArm2[] = {5, 4, 6, 5, -1, -1};
short int p3ForeArm1[] = {3, 6, 4, 7, -1, -1};
short int p3ForeArm2[] = {7, 4, 8, 3, -1, -1};
short int * figure3AllParts[] =
{
p3torso, p3Thigh1, p3Thigh2, p3LowerLeg1,
p3LowerLeg2,p3UpperArm1, p3UpperArm2,
p3ForeArm1, p3ForeArm2, 0
};

for (int k = 0; figure3AllParts[k] != 0; k++)
figure3.add(figure3AllParts[k]);

// Ask Microsoft Windows to clear the screen
system("cls");
// Form an array of all three figures
ImageMap *sequence[3] = {&figure1, &figure2, &figure3};

// Animate to create the appearance of
// running across the screen
k = 0;
int pos = 0;
while (pos <= 60 )
{
// Show the current image at the current position
sequence[k]->displayAt(pos, 3);
Sleep(400);
```

