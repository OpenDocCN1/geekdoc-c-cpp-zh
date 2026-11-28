

## 将对象传递给函数

**概念：** 类对象可以作为参数传递给函数。

在第6章中，你学习了如何将变量用作函数参数。类对象也可以作为参数传递给函数。例如，下面的函数有一个接收Rectangle对象的参数。

```cpp
void displayRectangle(Rectangle r)
{
    cout << "Length = " << r.getLength() << endl;
    cout << "Width = " << r.getWidth() << endl;
    cout << "Area = " << r.calcArea() << endl;
}
```

下面的代码行创建一个长度为15、宽度为10的Rectangle对象，然后将其传递给displayRectangle函数。

```cpp
Rectangle box(15, 10);
displayRectangle(box);
```

假设Rectangle类包含本示例中使用的成员函数，则displayRectangle函数将输出以下信息：

```
Length = 15
Width = 10
Area = 150
```

与普通变量一样，对象可以按值或按引用传递给函数。在Rectangle示例中，box是按值传递给displayRectangle函数的。这意味着displayRectangle接收box的副本。如果displayRectangle调用了任何Rectangle类的修改器函数，它们只会更改box的副本，而不会更改原始对象。如果函数需要存储或更改对象成员变量中的数据，则必须按引用将对象传递给它。

程序7-9说明了这一点。它有两个接收InventoryItem对象的函数。该对象按引用传递给storeValues，因为该函数需要调用一个类修改器函数，该函数将新值存储到对象中。该对象按值传递给showValues，因为该函数只需要使用访问器函数来检索和使用存储在对象数据成员中的值。请注意，在程序7-9中，InventoryItem类声明出现在storeValues和showValues函数原型之前。这一点很重要。因为两个函数都有InventoryItem对象作为参数，编译器在遇到任何引用它的内容之前必须知道InventoryItem是什么。否则将发生错误。

## 程序7-9

```cpp
// This program passes an object to a function. It passes it
// to one function by reference and to another by value.
#include <iostream>
#include <iomanip>
#include <string>
using namespace std;

class InventoryItem
{
   private:
      int partNum;       // Part number
      string description; // Item description
      int onHand;        // Units on hand
      double price;      // Unit price

   public:
      void storeInfo(int p, string d, int oH, double cost); // Prototype
      int getPartNum()
      { return partNum; }
      string getDescription()
      { return description; }
      int getOnHand()
      { return onHand; }
      double getPrice()
      { return price; }
};

// Implementation code for InventoryItem class function storeInfo
void InventoryItem::storeInfo(int p, string d, int oH, double cost)
{
   partNum = p;
   description = d;
   onHand = oH;
   price = cost;
}

// Function prototypes for client program
void storeValues(InventoryItem&); // Receives an object by reference
void showValues (InventoryItem);  // Receives an object by value
```

## 程序7-9（续）

```cpp
//************************************************** main **************************************************
int main()
{
    InventoryItem part;     // part is an InventoryItem object
    storeValues(part);
    showValues(part);
    return 0;
}
//**************************************************************
/*
   storeValues
   * This function stores user input data in the members of *
   * an InventoryItem object passed to it by reference.    *
   **************************************************************/
void storeValues(InventoryItem &item)
{
    int partNum;          // Local variables to hold user input
    string description;
    int qty;
    double price;
    // Get the data from the user
    cout << "Enter data for the new part number \n";
    cout << "Part number: ";
    cin >> partNum;
    cout << "Description: ";
    cin.get();     // Move past the '\n' left in the
                   // input buffer by the last input
    getline(cin, description);
    cout << "Quantity on hand: ";
    cin >> qty;
    cout << "Unit price: ";
    cin >> price;
    // Store the data in the InventoryItem object
    item.storeInfo(partNum, description, qty, price);
}
//**************************************************************
/*
   showValues
   * This function displays the member data stored in the *
   * InventoryItem object passed to it by value.          *
   **************************************************************/
void showValues(InventoryItem item)
{
    cout << fixed << showpoint << setprecision(2) << endl;
    cout << "Part Number : " << item.getPartNum() << endl;
    cout << "Description : " << item.getDescription() << endl;
    cout << "Units On Hand : " << item.getOnHand() << endl;
    cout << "Price       : $" << item.getPrice() << endl;
}
```

```
Program 7-9 (continued)
Program Output with Example Input Shown in Bold
Enter data for the new part number
Part number: 175[Enter]
Description: Hammer[Enter]
Quantity on hand: 12[Enter]
Unit price: 7.49[Enter]
Part Number : 175
Description : Hammer
Units On Hand : 12
Price : $7.49
```

## 常量引用参数

在程序7-9中，InventoryItem对象按值传递给了showValues函数。然而，按值传递对象需要复制对象的所有成员。这会减慢程序的执行时间，尤其是当它有许多成员时。按引用传递对象更快，因为不需要复制，因为函数可以访问原始对象。出于这个原因，通常更倾向于按引用传递对象。

然而，按引用传递对象确实有一个缺点。因为函数可以访问原始对象，所以它可以调用其修改器函数并更改其成员数据。这就是为什么当我们想要保护变量内容时，通常不按引用传递变量。幸运的是，有一个解决方案。为了在对象作为参数传递时保护它，而不必复制它，可以将其作为常量引用传递。这意味着将原始对象的引用传递给函数，但它不能调用任何修改器函数或更改对象的任何成员数据。它只能调用已被指定为常量函数的访问器函数。

要将参数声明为常量引用参数，我们必须在函数原型和函数头的参数列表中放置关键字const。下面是如果将程序7-9中的showValues函数的原型和头更改为使用常量引用参数，它们的样子。

```cpp
void showValues (const InventoryItem&)       // Function prototype
void showValues (const InventoryItem& item)  // Function header
```

现在showValues函数只能调用其函数原型和头中也列出了关键字const的InventoryItem函数，如下所示：

```cpp
double getPrice() const
```

如果showValues尝试调用任何其他InventoryItem函数，将发生编译器错误。请注意，当showValues被修改为具有常量引用参数时，只有函数原型和头被更改以包含单词const。showValues函数的函数体和对showValues的调用不变。

## 从函数返回对象

就像可以编写函数来返回int、double或其他数据类型一样，也可以设计函数来返回对象。事实上，你以前这样做过，当你从函数返回一个字符串时，因为字符串是一个对象。当函数返回对象时，它通常创建类的一个局部实例，设置其数据成员，然后返回它。下面是一个示例，说明程序7-9中使用的InventoryItem对象如何在storeValues函数中创建，然后返回到调用函数。请注意，这个新版本的storeValues函数不接受任何参数，其返回类型现在是InventoryItem而不是void。

```cpp
InventoryItem storeValues()
{
   InventoryItem tempItem;   // Local InventoryItem object
   int partNum;              // Local variables to hold user input
   string description;
   int qty;
   double price;

   // Code to get the data from the user goes here.

   // Store the data in the InventoryItem object and return it.
   tempItem.storeInfo(partNum, description, qty, price);
   return tempItem;
}
```

然后main函数可以这样创建part：

```cpp
InventoryItem part = storeValues();
```

程序7-10修订了程序7-9，以包含我们刚刚讨论的技术。之前名为storeValues的函数被重命名为createItem，因为它现在创建一个InventoryItem对象并将其返回给main。showValues函数现在以常量引用接收part，而不是像以前那样按值传递。

## 程序7-10

```cpp
1 // This program uses a constant reference parameter.
2 // It also shows how to return an object from a function.
3 #include <iostream>
4 #include <iomanip>
5 #include <string>
6 using namespace std;
7
```

