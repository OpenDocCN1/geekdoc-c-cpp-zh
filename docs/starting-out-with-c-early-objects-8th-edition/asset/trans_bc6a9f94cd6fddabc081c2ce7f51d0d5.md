

请注意，wholesale 和 retail 并不是 widget 的成员；pricing 才是。要访问 wholesale 和 retail，必须先访问 widget 的 pricing 成员，然后，因为它是一个 Costs 结构，才能访问其 wholesale 和 retail 成员。还要注意，与所有结构一样，访问成员时使用的是成员名，而不是结构名。下面的语句是不合法的。

```
cout << widget.retail;        // Wrong!
cout << widget.Costs.wholesale;  // Wrong!
```

在决定是否使用嵌套结构时，请考虑各个成员之间的关系。结构将逻辑上属于同一组的项目捆绑在一起。通常，结构的成员是描述某个对象的属性。在我们的示例中，对象是 widget，其部件编号、描述以及批发价和零售价都是其属性。当某些属性相关并构成对象属性的逻辑子组时，将它们捆绑在一起并使用嵌套结构是有意义的。请注意程序 7-14 中内部结构的属性相关性，它使用了嵌套结构。

## 程序 7-14

```
// This program demonstrates the use of a nested structure.
#include <iostream>
#include <iomanip>
#include <string>
using namespace std;

struct CostInfo
{
   double food,      // Food costs
          medical,   // Medical costs
          license,   // License fee
          misc;      // Miscellaneous costs
};

struct PetInfo
{
   string name;     // Pet name
   string type;     // Pet type
   int   age;       // Pet age

   CostInfo cost;   // A PetInfo structure has a CostInfo structure
                    // nested inside as one of its members

   PetInfo()        // Default constructor
   {  name = "unknown";
      type = "unknown";
      age = 0;
      cost.food = cost.medical = cost.license = cost.misc = 0.00;
   }
};
```

## 程序 7-14（续）

```
31
32 int main()
33 {
34     // Define a PetInfo structure variable called pet
35     PetInfo pet;
36
37     // Assign values to the pet member variables.
38     // Notice that cost.misc is not assigned a value,
39     // so it remains 0, as set by the constructor.
40     pet.name = "Sassy";
41     pet.type = "cat";
42     pet.age = 5;
43     pet.cost.food = 300.00;
44     pet.cost.medical = 200.00;
45     pet.cost.license = 7.00;
46
47     // Display the total annual costs for the pet
48     cout << fixed << showpoint << setprecision(2);
49     cout << "Annual costs for my " << pet.age << "-year-old "
50         << pet.type << " " << pet.name << " are $"
51         << (pet.cost.food + pet.cost.medical +
52         pet.cost.license + pet.cost.misc) << endl;
53     return 0;
54 }
```

## 示例输出

我的 5 岁猫 Sassy 的年费用为 $507.00

## 检查点

- 7.26 为名为 Student 的结构编写结构声明，以保存关于学生的以下数据：
- ID（int）
- 入学年份（int）
- GPA（double）
- 然后编写定义语句，创建以下两个学生变量，并使用初始化列表对其进行初始化。
- 变量 s1 的 ID 号应为 1234，入学年份为 2008，GPA 为 3.41。
- 变量 s2 的 ID 号应为 5678，入学年份为 2010。GPA 成员应保持未初始化。

- 7.27 为名为 Account 的结构编写结构声明，以保存关于储蓄账户的以下数据。包含一个构造函数，允许为所有四个成员传入数据值。
- 账户号码（string）
- 账户余额（double）
- 利率（double）
- 平均月余额（double）

现在编写一个 Account 变量的定义语句，使用以下数据初始化其成员：
账户号码：ACZ42137
账户余额：$4512.59
利率：4%
平均月余额：$4217.07

7.28 以下程序骨架（完成后）会要求用户输入关于他或她最喜欢的电影的以下信息：
电影名称
电影导演姓名
电影上映年份

通过声明保存此信息的结构、定义结构变量并编写所需的单独语句来完成程序。

```
#include <iostream>
#include <string>
using namespace std;

// Write the structure declaration to hold the movie information.

int main()
{
    // Define the structure variable here.

    cout << "Enter the following information about your "
         << " favorite movie.\n" << "Name: ";
    // Write a statement here that lets the user enter a movie name.
    // Store it in the appropriate structure member.

    cout << "Director: ";
    // Write a statement here that lets the user enter the director's
    // name. Store it in the appropriate structure member.

    cout << "Year of Release: ";
    // Write a statement here that lets the user enter the movie
    // release year. Store it in the appropriate structure member.

    cout << "\nHere is information on your favorite movie.\n";
    // Write statements here that display the information
    // just entered into the structure variable.
    return 0;
}
```

7.29 为名为 Location 的结构编写声明，包含以下三个 double 类型的成员变量：纬度、经度和高度。

7.30 为名为 City 的结构编写声明，该结构具有成员 cityName（字符串）和 position（Location 结构，如上声明）。然后定义一个名为 destination 的变量，它是 City 结构的一个实例。

7.31 编写赋值语句，将以下信息存储在 destination 中。
城市名称：Tupelo
纬度：34.28 // 北纬 34.28 度
经度：-88.77 // 西经 88.77 度
高度：361.0 // 海拔英尺数

## 将结构传递给函数

结构变量，就像类对象一样，可以按值、按引用和按常量引用传递给函数。默认情况下，它们是按值传递的。这意味着会复制整个原始结构并将其传递给函数。由于除非结构非常小，否则不希望花时间复制整个结构，因此结构通常按引用传递给函数。然而，这使函数可以访问原始结构的成员变量，从而更改它们。如果你不希望函数更改任何成员变量的值，则应将结构变量作为常量引用传递给它。

程序 7-15 是程序 7-9 的修改版，它定义了一个结构变量并将其传递给两个函数。

```
Program 7-15

1 // This program passes a structure variable to one function
2 // by reference and to another as a constant reference.
3 #include <iostream>
4 #include <iomanip>
5 #include <string>
6 using namespace std;
7
8 struct InvItem // Holds data for an inventory item
9 {
10 int partNum; // Part number
11 string description; // Item description
12 int onHand; // Units on hand
13 double price; // Unit price
14 };
15
16 // Function prototypes
17 void getItemData(InvItem &); // Function getItemData will receive an
18 // InvItem structure passed to it by
19 // reference so new values can be stored
20 // in its member variables.
21
22 void showItem(const InvItem &);
23 // Function showItem will receive an
24 // InvItem structure passed to it as a
25 // constant reference because showItem
26 // just needs display member variable
27 // values, not change them.
28 int main()
29 {
30 InvItem part; // Define an InvItem structure variable.
31
32 getItemData(part);
33 showItem(part);
34 return 0;
35 }
```

## 程序 7-15（续）

```
36
37 /*****************************************************************
38 * getItemData
39 * This function stores data input by the user in the members of an *
40 * InvItem structure variable passed to the function by reference. *
41 ******************************************************************/
42 void getItemData(InvItem &item)
43 {
44     cout << "Enter the part number: ";
45     cin >> item.partNum;
46     cout << "Enter the part description: ";
47     cin.get(); // Move past the '\n' left in the
48     // input buffer by the last input.
49     getline(cin, item.description);
50     cout << "Enter the quantity on hand: ";
51     cin >> item.onHand;
52     cout << "Enter the unit price: ";
53     cin >> item.price;
54 }
55
56 /*****************************************************************
57 * showItem
58 * This function displays the data stored in the members of an *
59 * InvItem structure variable passed to it as a constant reference. *
60 ******************************************************************/
61 void showItem(const InvItem &item)
62 {
63     cout << fixed << showpoint << setprecision(2) << endl;
64     cout << "Part Number : " << item.partNum << endl;
65     cout << "Description : " << item.description << endl;
66     cout << "Units On Hand: " << item.onHand << endl;
67     cout << "Price : $" << item.price << endl;
68 }
```

## 程序输出（示例输入以粗体显示）

输入部件编号：800[Enter]
输入部件描述：Screwdriver[Enter]
输入手头数量：135[Enter]
输入单价：1.25[Enter]

部件编号：800
描述：Screwdriver
手头数量：135
价格：$1.25

