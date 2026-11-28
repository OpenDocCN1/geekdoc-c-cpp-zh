

## 程序 7-10（续）

```cpp
class InventoryItem
{
private:
    int partNum;       // Part number
    string description; // Item description
    int onHand;        // Units on hand
    double price;      // Unit price

public:

    void storeInfo(int p, string d, int oH, double cost); // Prototype

    int getPartNum() const       // The get functions have all been made
    { return partNum; }          // const functions. This ensures they
    // cannot alter any class member data.
    string getDescription() const
    { return description; }

    int getOnHand() const
    { return onHand; }

    double getPrice() const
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
InventoryItem createItem();       // Returns an InventoryItem object
void showValues (const InventoryItem&); // Receives a reference to an
// InventoryItem object.

//**************** main *********************
int main()
{
    InventoryItem part = createItem();
    showValues(part);
    return 0;
}
```

## 程序 7-10（续）

```cpp
/******************************************************************
*
* createItem
* This function stores user input data in the members of a *
* locally defined InventoryItem object, then returns it. *
******************************************************************/
InventoryItem createItem()
{
    InventoryItem tempItem; // Local InventoryItem object
    int partNum; // Local variables to hold user input
    string description;
    int qty;
    double price;
    // Get the data from the user
    cout << "Enter data for the new part number \n";
    cout << "Part number: ";
    cin >> partNum;
    cout << "Description: ";
    cin.get(); // Move past the '\n' left in the
    getline(cin, description); // input buffer by the last input
    cout << "Quantity on hand: ";
    cin >> qty;
    cout << "Unit price: ";
    cin >> price;
    // Store the data in the InventoryItem object and return it
    tempItem.storeInfo(partNum, description, qty, price);
    return tempItem;
}
/******************************************************************
*
* showValues
* This function displays the member data in the InventoryItem *
* object passed to it. Because it was passed as a constant *
* reference, showValues accesses the original object, not a *
* copy, but it can only call member functions declared to be *
* const. This prevents it from calling any mutator functions. *
******************************************************************/
void showValues(const InventoryItem &item)
{
    cout << fixed << showpoint << setprecision(2) << endl;
    cout << "Part Number : " << item.getPartNum() << endl;
    cout << "Description : " << item.getDescription() << endl;
    cout << "Units On Hand: " << item.getOnHand() << endl;
    cout << "Price : $" << item.getPrice() << endl;
}
```

程序输出与程序 7-9 相同。

## 检查点

- 7.15 私有类成员函数可以由以下哪项调用
- A) 任何其他函数
- B) 同一类中的仅公有函数
- C) 同一类中的仅私有函数
- D) 同一类中的任何函数

- 7.16 当对象传递给函数时，如果对象是以下哪种方式，则会制作其副本
- A) 按值传递
- B) 按引用传递
- C) 按常量引用传递
- D) 以上皆是

- 7.17 如果函数将对象作为参数接收，并且需要更改对象的成员数据，则对象应
- A) 按值传递
- B) 按引用传递
- C) 按常量引用传递
- D) 以上皆非

- 7.18 判断正误：对象可以传递给函数，但不能由函数返回。

- 7.19 判断正误：当对象传递给函数，但函数不应更改它时，最好按值传递。

## 7.10 对象组合

**概念：** 一个类可以拥有一个成员变量，该变量是另一个类的实例。

有时，将一个类的对象嵌套在另一个类中很有帮助。例如，考虑以下声明：

```cpp
class Rectangle
{
   private:
      double length;
      double width;
   public:
      void setLength(double);
      void setWidth(double);
      double getLength();
      double getWidth();
      double calcArea();
};
```

```cpp
class Carpet
{
   private:
      double pricePerSqYd;
      Rectangle size; // size is an instance of
                     // the Rectangle class
   public:
      void setPricePerYd(double p);
      void setDimensions(double l, double w);
      double getTotalPrice();
};
```

请注意，Carpet 类有一个名为 size 的成员变量，它是 Rectangle 类的一个实例。Carpet 类可以使用此对象来存储房间尺寸并计算地毯购买的面积。图 7-4 说明了两个类的关系。当一个像这样嵌套在另一个类中时，这称为对象组合。

## 图 7-4

![](img/b0fd593dc94af7459b788a558d2ae110_477_0.png)

程序 7-11 使用这两个类来创建一个计算地毯价格的应用程序。

```cpp
Program 7-11
1 // This program nests one class inside another. It has a class
2 // with a member variable that is an instance of another class.
3 #include <iostream>
4 using namespace std;
5
6 class Rectangle
7 {
8    private:
9       double length;
10      double width;
```

## 程序 7-11（续）

```cpp
public:
    void setLength(double len)
    {   length = len;   }

    void setWidth(double wid)
    {   width = wid;    }

    double getLength()
    {   return length;  }

    double getWidth()
    {   return width;   }

    double calcArea()
    {   return length * width;  }
};
class Carpet
{
private:
    double pricePerSqYd;
    Rectangle size;       // size is an instance of
                          // the Rectangle class
public:
    void setPricePerYd(double p)
    {   pricePerSqYd = p; }

    void setDimensions(double len, double wid)
    {   size.setLength(len/3);    // Convert feet to yards
        size.setWidth (wid/3);
    }

    double getTotalPrice()
    {   return (size.calcArea() * pricePerSqYd);  }
};
// ***************** Client Program ****************
int main()
{
    Carpet purchase;      // This variable is a Carpet object
    double pricePerYd;
    double length;
    double width;
    cout << "Room length in feet: ";
    cin >> length;
    cout << "Room width in feet : ";
    cin >> width;
    cout << "Carpet price per sq. yard: ";
    cin >> pricePerYd;
```

```cpp
Program 7-11 (continued)

61
62 purchase.setDimensions(length, width);
63 purchase.setPricePerYd(pricePerYd);
64
65 cout << "In the total price of my new " << length << " x " << width
66 << " carpet is $" << purchase.getTotalPrice() << endl;
67
68 return 0;
69 }
```

程序输出（示例输入以粗体显示）

房间长度（英尺）：**16.5**[回车]
房间宽度（英尺）：**12**[回车]
地毯价格（每平方码）：**22.49**[回车]

我的新 16.5 x 12 地毯的总价为 $494.78

让我们更仔细地查看程序 7-11。请注意，客户端程序定义了一个名为 purchase 的 Carpet 对象，它仅用于调用 Carpet 类函数，而不调用 Rectangle 类函数。它甚至不知道 Carpet 类内部有一个 Rectangle 对象。另请注意，在第 39、40 和 44 行中，Carpet 类函数如何调用 Rectangle 函数。就像用户程序通过其 Carpet 对象的名称调用 Carpet 函数一样，Carpet 类函数必须通过其 Rectangle 对象的名称调用 Rectangle 函数。在第 32 行中定义的 Rectangle 对象名为 size。这就是为什么 Carpet 函数进行如下调用：

```cpp
size.calcArea()
```

## 检查点

- 7.20 假设 Map 类有一个名为 position 的成员变量，它是 Location 类的一个实例。Location 类有一个名为 latitude 的私有成员变量和一个名为 getLatitude 的公共成员函数。以下哪行代码可以正确获取并返回存储在 latitude 中的值？

- A) return Location.latitude;
- B) return Location.getLatitude();
- C) return position.latitude;
- D) return position.getLatitude();

- 7.21 编写一个名为 Circle 的类声明，该类具有数据成员 radius（double 类型）以及成员函数 setRadius 和 calcArea。将这些函数编写为内联函数。

