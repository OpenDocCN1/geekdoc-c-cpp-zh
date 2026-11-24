

| 16 | else |
| 17 | printf("Structure variables are unequal\n"); |
| 18 | if(var3==var4 && var3.a==var4.a && var3.c==var4.c) |
| 19 | printf("Structure constants are equal\n"); |
| 20 | else |
| 21 | printf("Structure constants are unequal\n"); |
| 22 | } |

程序 9-12 | 说明如何判断两个结构体对象是否相等的程序

## 9.2.3.2 分离操作

分离操作作用于结构体对象的各个成员。结构体对象的各个成员就像普通对象（即变量和常量）。因此，任何适用于特定类型对象的操作都可以应用于该类型的结构体成员。程序 9-13 中的代码片段说明了对结构体变量成员进行分离操作。

| 行 | Prog 9-13.c | 输出窗口 |
| :--- | :--- | :--- |
| 1 | //Segregate operations | 请输入书名、作者、页数和价格： |
| 2 | #include<stdio.h> | 智慧之书 |
| 3 | struct book | 斯蒂芬·W·K·谭 |
| 4 | { | 480 |
| 5 | char title[25]; | 225 |
| 6 | char author[20]; | 请输入书2的书名、作者、页数和价格： |
| 7 | int pages; | 谁动了我的奶酪？ |
| 8 | float price; | 斯宾塞·约翰逊博士 |
| 9 | ; | 400 |
| 10 | main() | 210 |
| 11 | { | |
| 12 | struct book book1, book2; | 第二版中，书籍页数增加了 100 |
| 13 | printf("Enter title, author name, pages and price of book1\n"); | 书籍成本增加了 10% |
| 14 | gets(book1.title); | |
| 15 | gets(book1.author); | |
| 16 | scanf("%d %f",&book1.pages,&book1.price); | 第二版中：book1 有 580 页 |
| 17 | fflush(stdin); | book1 第二版的价格是 247.500000 卢比 |
| 18 | printf("Enter title, author name, pages and price of book2\n"); | 第二版中：book2 有 500 页 |
| 19 | gets(book2.title); | book2 第二版的价格是 231.000000 卢比 |
| 20 | gets(book2.author); | |
| 21 | scanf("%d %f",&book2.pages,&book2.price); | |
| 22 | printf("\nIn second edition,the pages of books are increased by 100\n"); | |
| 23 | printf("The cost of books is increased by 10%\n\n"); | |
| 24 | // Operations on individual members | |
| 25 | book1.pages+=100; | |
| 26 | book2.pages+=100; | |
| 27 | book1.price=book1.price*110/100; | |
| 28 | book2.price=book2.price*110/100; | |
| 29 | printf("In second edition: book1 has %d pages\n",book1.pages); | |
| 30 | printf("The second edition of book1 is of Rs. %f\n",book1.price); | |
| 31 | printf("\nSecond edition: book2 has %d pages\n",book2.pages); | |
| 32 | printf("The second edition of book2 is of Rs. %f\n",book2.price); | |
| 33 | } | |

程序 9-13 | 说明对结构体对象各个成员进行操作的程序

## 9.3 结构体指针

与其他任何类型一样，可以创建指向结构体类型的指针。结构体指针具有以下优点：

- 1. 操作结构体指针比操作结构体本身更容易。
- 2. 将结构体指针作为参数传递给函数，比传递结构体本身更高效。结构体指针的大小通常小于结构体本身的大小。因此，与传递结构体相比，将结构体指针作为参数传递给函数需要的数据移动更少。
- 3. 某些奇妙的数据结构（例如链表、树等）使用包含结构体指针的结构体。结构体指针在它们的成功实现中起着重要作用。

## 9.3.1 声明指向结构体的指针

声明指向结构体的指针的一般形式为：

```
[storage_class_specifier] [type_qualifier] struct named_structure_type* identifier_name[=value[...]];
```

声明指向结构体的指针的重要要点如下：

- 1. 方括号内的术语是可选的，可能不出现在声明语句中。**粗体**显示的术语是结构体指针声明语句的必填部分。
- 2. 只有当结构体类型有名称时，才能在单独的声明语句中声明指向该结构体类型的指针。如果结构体类型无名称，则应在结构体定义时创建结构体指针，如程序 9-14 所示。
- 3. 声明的结构体指针可以选择用左值进行初始化。初始化左值应为适当类型，否则会出现编译错误。

程序 9-14 中的代码片段说明了指向结构体的指针的声明。

| 行 | Prog 9-14.c | 输出窗口 (Borland TC 4.5) |
| :--- | :--- | :--- |
| 1 | //Pointers to structures | pt1 和 pt2 的地址是 2397:0076 2397:2292 |
| 2 | #include<stdio.h> | ptr1 和 ptr2 的地址是 2397:0087 2397:228E |
| 3 | struct coord | ptr1 和 ptr2 指向 2397:0076 2397:2292 |
| 4 | { | 类型 (struct coord) 的大小是 6 |
| 5 | int x, y, z; | 类型 (struct coord) 的大小是 4 |
| 6 | } ptr1={2,3,5}, *ptr1; // <--Declaration of structure pointer at the | |
| 7 | // time of structure definition | |
| 8 | main() | |
| 9 | { | |
| 10 | struct coord pt2={4,5,6}; | |
| 11 | struct coord *ptr2=&pt2; // <--Declaration of structure pointer in a | |
| 12 | // separate declaration statement | |
| 13 | ptr1=&pt1; | |
| 14 | printf("Addresses of pt1 and pt2 are %p %p\n", &pt1,&pt2); | |
| 15 | printf("Addresses of ptr1 and ptr2 are %p %p\n",&ptr1,&ptr2); | |
| 16 | printf("ptr1 and ptr2 point to %d %d\n",*ptr1,*ptr2); | |
| 17 | printf("Size of type (struct coord) is %d\n",sizeof(struct coord)); | |
| 18 | printf("Size of type (struct coord) is %d\n",sizeof(struct coord)); | |
| 19 | printf("ptr1 and ptr2 take %d bytes\n",sizeof(ptr1)); | |
| 20 | printf("ptr1 and ptr2 take %d bytes\n",sizeof(*ptr1)); | |
| 21 | } | |

ptr1 和 ptr2 占用 6 字节
ptr1 和 ptr2 占用 4 字节

备注：

- 由于内存分配完全是随机的，不同时间或不同机器上多次执行的输出可能会有所不同
- 如果使用 Borland Turbo C 3.0 执行，将只打印偏移地址，且打印的 struct coord、ptr1 和 ptr2 的大小为 2 字节。

![](img/3d14756609e8eafda95ec23c7624d706_571_0.png)

程序 9-14 | 说明结构体类型指针的声明和使用的程序

## 9.3.2 通过结构体指针访问结构体成员

结构体对象的成员可以通过以下两种方式之一通过指向结构体对象的指针来访问：

- 1. 使用解引用或间接运算符和直接成员访问运算符
- 2. 使用间接成员访问运算符（即 ->，称为箭头运算符）

通过指向结构体对象的指针访问结构体成员的重要要点如下：

- 1. 使用解引用和点运算符通过指向结构体对象的指针访问结构体成员的一般形式为：
     `*(pointer_to_structure_type).structure_member_name`
- 2. 必须对解引用运算符和结构体指针加括号，因为点运算符的优先级高于解引用运算符。
- 3. 结构体对象的成员也可以通过指向结构体对象的指针，仅使用一个运算符来访问，该运算符称为间接成员访问运算符或箭头运算符。此类访问的一般形式为：
     `pointer_to_structure_object->structure_member_name`
- 4. 箭头运算符由连字符 (-) 和右箭头 (>) 组成，中间没有空格。
- 5. 表达式 `pointer_to_structure_object->structure_member_name` 与表达式 `(*pointer_to_structure_object).structure_member_name` 等效。

程序 9-15 中的代码片段说明了通过结构体指针访问结构体成员。

| 行 | Program 9-15.c | 输出窗口 |
| :--- | :--- | :--- |
| 1 | //Accessing structure members via pointer to the structure object | Pt 的坐标是 (2,3) |
| 2 | #include<stdio.h> | Pt 的坐标是 (2,3) |
| 3 | struct coord | 备注： |
| 4 | { | • 在第 11 行，结构体成员是通过指向结构体对象的指针，使用解引用运算符和直接成员访问运算符来访问的 |
| 5 | int x, y; | • 在第 12 行，结构体成员是使用间接成员访问运算符来访问的 |
| 6 | }; | |
| 7 | main() | |
| 8 | { | |
| 9 | struct coord pt={2,3}; | |
| 10 | struct coord *ptr=&pt; | |
| 11 | printf("Coordinates of Pt are (%d,%d)\n", (*ptr).x, (*ptr).y); | |
| 12 | printf("Coordinates of Pt are (%d,%d)\n",ptr->x,ptr->y); | |
| 13 | } | |

程序 9-15 | 说明通过结构体指针访问结构体成员的程序

## 9.4 结构体数组

可以创建元素为结构体类型的数组。这样的数组称为结构体数组。考虑在程序 9-13 中定义的结构体类型 struct book。书名、作者、页数和价格等信息可以存储在 struct book 类型的变量中。我们在程序 9-13 中创建了此类型的变量 book1 和 book2，以存储两本书的指定信息。现在，假设我们需要存储图书馆中若干本书的信息。要存储多本书的信息，为每本书创建单独的变量是不可行的。在这里，结构体数组提供了一种方便的方式来存储图书馆中书籍的信息。程序 9-16 中的代码片段说明了结构体数组的用途。

| 行 | Prog 9-16.c | 输出窗口 (Borland Turbo C 4.5) |
| :--- | :--- | :--- |
| 1 | //Array of structures | 请输入书籍信息： |
| 2 | #include<stdio.h> | 请输入书名：法律与律师 |
| 3 | #include<conio.h> | 请输入作者姓名：M K 甘地 |
| 4 | #define MAXBOOKS 10 | 请输入书籍页数：200 |
| 5 | struct book | 请输入书籍价格：125 |
| 6 | { | 是否要输入更多信息(Y/N)：Y |
| 7 | char title[30]; | 请输入书籍信息：2 |
| 8 | char author[30]; | 请输入书名：超级大国的兴衰 |
| 9 | int pages; | 请输入作者姓名：保罗 |

