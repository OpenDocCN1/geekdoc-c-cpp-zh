
在程序 7-8 中，私有函数 isNewLargest 被编写出来，目的是创建一个更模块化的类，其代码易于遵循。该程序本可以不编写此函数。然而，在这种情况下，addNumber 函数本身将不得不处理将新值与 largest 进行比较的额外工作。在后续章节中，你将遇到许多示例，其中使用私有函数是必不可少的。

## 7.9 将对象传递给函数

**概念：** 类对象可以作为参数传递给函数。

在第 6 章中，你学习了如何将变量用作函数参数。类对象也可以作为参数传递给函数。例如，以下函数具有一个接收 Rectangle 对象的参数。

```
void displayRectangle(Rectangle r)
{
   cout << "Length = " << r.getLength() << endl;
   cout << "Width = " << r.getWidth() << endl;
   cout << "Area = " << r.getArea() << endl;
}
```

以下代码行创建一个长度为 15、宽度为 10 的 Rectangle 对象，然后将其传递给 displayRectangle 函数。

```
Rectangle box(15, 10);
displayRectangle(box);
```

假设 Rectangle 类包含本示例中使用的成员函数，则 displayRectangle 函数将输出以下信息：

> 长度 = 15
> 宽度 = 10
> 面积 = 150

与普通变量一样，对象可以按值或按引用传递给函数。在 Rectangle 示例中，box 是按值传递给 displayRectangle 函数的。这意味着 displayRectangle 接收的是 box 的副本。如果 displayRectangle 调用了任何 Rectangle 类的修改器函数，它们只会更改 box 的副本，而不会更改原始对象。如果函数需要存储或更改对象成员变量中的数据，则必须按引用将对象传递给它。

程序 7-9 说明了这一点。它有两个接收 InventoryItem 对象的函数。该对象按引用传递给 storeValues，因为该函数需要调用一个类修改器函数，该函数将新值存储到对象中。该对象按值传递给 showValues，因为该函数只需要使用访问器函数来检索和使用存储在对象数据成员中的值。请注意，在程序 7-9 中，InventoryItem 类声明出现在 storeValues 和 showValues 函数原型之前。这一点很重要。因为这两个函数都有 InventoryItem 对象作为参数，编译器在遇到任何引用它的内容之前必须知道 InventoryItem 是什么。否则将发生错误。

## Program 7-9

```
1 // This program passes an object to a function. It passes it
2 // to one function by reference and to another by value.
3 #include <iostream>
4 #include <iomanip>
5 #include <string>
6 using namespace std;
7
8 class InventoryItem
9 {
10 private:
11 int partNum; // Part number
12 string description; // Item description
13 int onHand; // Units on hand
14 double price; // Unit price
15
16 public:
17 void storeInfo(int p, string d, int oH, double cost); // Prototype
18
19 int getPartNum()
20 { return partNum; }
21
22 string getDescription()
23 { return description; }
24
25 int getOnHand()
26 { return onHand; }
27
28 double getPrice()
29 { return price; }
30
31 };
32
33 // Implementation code for InventoryItem class function storeInfo
34 void InventoryItem::storeInfo(int p, string d, int oH, double cost)
35 {
36 partNum = p;
37 description = d;
38 onHand = oH;
39 price = cost;
40 }
41
42 // Function prototypes for client program
43 void storeValues(InventoryItem&); // Receives an object by reference
44 void showValues (InventoryItem); // Receives an object by value
```

## Program 7-9 (continued)

```
45 //******** main **********
46 int main()
47 {
48 InventoryItem part; // part is an InventoryItem object
49
50 storeValues(part);
51 showValues(part);
52 return 0;
53 }
54
55 /************************** storeValues ***************************/
56 *
57 * This function stores user input data in the members of *
58 * an InventoryItem object passed to it by reference. *
59 ***************************************************************/
60 void storeValues(InventoryItem &item)
61 {
62 int partNum;
63 string description; // Local variables to hold user input
64 int qty;
65 double price;
66
67 // Get the data from the user
68 cout << "Enter data for the new part number \n";
69 cout << "Part number: ";
70 cin >> partNum;
71 cout << "Description: ";
72 cin.get(); // Move past the '\n' left in the
73 // input buffer by the last input
74 getline(cin, description);
75 cout << "Quantity on hand: ";
76 cin >> qty;
77 cout << "Unit price: ";
78 cin >> price;
79
80 // Store the data in the InventoryItem object
81 item.storeInfo(partNum, description, qty, price);
82 }
83
84 /************************** showValues ***************************/
85 *
86 * This function displays the member data stored in the *
87 * InventoryItem object passed to it by value. *
88 ***************************************************************/
89 void showValues(InventoryItem item)
90 {
91 cout << fixed << showpoint << setprecision(2) << endl;
92 cout << "Part Number : " << item.getPartNum() << endl;
93 cout << "Description : " << item.getDescription() << endl;
94 cout << "Units On Hand : " << item.getOnHand() << endl;
95 cout << "Price : $ " << item.getPrice() << endl;
96 }
```

## Program 7-9 (continued)

```
Program Output with Example Input Shown in Bold
Enter data for the new part number
Part number: 175[Enter]
Description: Hammer[Enter]
Quantity on hand: 12[Enter]
Unit price: 7.49[Enter]

Part Number : 175
Description : Hammer
Units On Hand: 12
Price : $7.49
```

## 常量引用参数

在程序 7-9 中，InventoryItem 对象按值传递给了 showValues 函数。然而，按值传递对象需要复制对象的所有成员。这会减慢程序的执行时间，尤其是当对象有许多成员时。另一方面，按引用传递对象时，不需要复制，因为函数可以访问原始对象。出于这个原因，通常更倾向于按引用传递对象。

然而，按引用传递对象也有缺点。因为函数可以访问原始对象，所以它可以调用其修改器函数并更改其成员数据。这就是为什么当我们希望保护变量内容时，通常不会按引用传递变量。幸运的是，有一个解决方案。为了在对象作为参数传递时对其进行保护，而无需复制，可以将其作为常量引用传递。这意味着将原始对象的引用传递给函数，但它不能调用任何修改器函数或更改对象的任何成员数据。它只能调用已被指定为常量函数的访问器函数。

要将参数声明为常量引用参数，必须在函数原型和函数头的参数列表中放置关键字 const。以下是如果将程序 7-9 中的 showValues 函数更改为使用常量引用参数，其函数原型和头部的样子：

```
void showValues(const InventoryItem &item); // Function prototype
void showValues (const InventoryItem &item) // Function header
```

现在，showValues 函数只能调用其函数原型和头部中也列出了关键字 const 的 InventoryItem 函数，如下所示：

```
double getPrice() const
```

如果 showValues 尝试调用任何其他 InventoryItem 函数，将发生编译器错误。请注意，当 showValues 修改为具有常量引用参数时，只有函数原型和头部被更改以包含单词 const。showValues 函数的函数体和对 showValues 的调用不会更改。

## 从函数返回对象

正如函数可以编写为返回 int、double 或其他数据类型一样，它们也可以设计为返回对象。事实上，你以前就做过这件事，当你从函数返回一个 string 时，因为 string 是一个对象。当函数返回对象时，它通常会创建类的局部实例，设置其数据成员，然后返回它。以下是一个示例，说明程序 7-9 中使用的 InventoryItem 对象如何在 storeValues 函数中创建，然后返回到调用函数。请注意，storeValues 函数的这个新版本不接受任何参数，其返回类型现在是 InventoryItem 而不是 void。

```
InventoryItem storeValues()
{
    InventoryItem tempItem; // Local InventoryItem object
    int partNum; // Local variables to hold user input
    string description;
    int qty;
    double price;

    // Code to get the data from the user goes here.

    // Store the data in the InventoryItem object and return it.
    tempItem.storeInfo(partNum, description, qty, price);
    return tempItem;
}
```

main 函数随后可以这样创建 part：

```
InventoryItem part = storeValues();
```

程序 7-10 修订了程序 7-9，以融入我们刚刚讨论的技术。以前名为 storeValues 的函数现已重命名为 createItem，因为它现在创建一个 InventoryItem 对象并将其返回到 main。showValues 函数现在将 part 作为常量引用接收，而不是像以前那样按值传递。

## Program 7-10

```
1 // This program uses a constant reference parameter.
2 // It also shows how to return an object from a function.
3 #include <iostream>
4 #include <iomanip>
5 #include <string>
6 using namespace std;
7
```
