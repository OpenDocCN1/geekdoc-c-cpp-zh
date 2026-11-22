

图 8-20 显示了一个 Salesperson 类。它也与您创建和使用的许多类相似。

```cpp
class Salesperson
{
   private:
      int idNum;
      string name;
   public:
      void setIdNum(int);
      void setName(string);
      void display();
};
void Salesperson::setIdNum(int id)
{
   idNum = id;
}
void Salesperson::setName(string lastName)
{
   name = lastName;
}
void Salesperson::display()
{
   cout << "Salesperson #" << idNum << " " << name << endl;
}
```

图 8-20 Salesperson 类

图 8-21 显示了一个 Transaction 类。要表示销售交易，您希望包含交易编号以及有关所售商品和销售它的销售人员的信息。您可以编写一个包含带有商品和销售人员数据的单独字段的交易类，例如商品库存编号和价格，以及销售人员 ID 编号和姓名，但重用已创建和测试的 InventoryItem 和 Salesperson 类更高效。当您在另一个类对象中创建类对象时，可以将包含的对象称为成员对象。面向对象编程的一个好处是，您可以将精心制作的组件作为成员对象重用，而不是每次创建类时都从头开始。

> 软件行业的一个新兴领域是 RAD——快速应用程序开发。其重点是在更短的时间内向客户交付可用的软件产品。支持 RAD 的技术之一是重用精心设计的组件。

```cpp
class Transaction
{
   private:
      int transNum;
      InventoryItem itemSold;
      Salesperson seller;
   public:
      Transaction(int, int, double, int, string);
      void display();
};
Transaction::Transaction(int num, int item, double pr,
   int salesID, string name)
{
   transNum = num;
   itemSold.setStockNum(item);
   itemSold.setPrice(pr);
   seller.setIdNum(salesID);
   seller.setName(name);
}
void Transaction::display()
{
   cout << "Data for transaction #" << transNum << endl;
   itemSold.display();
   seller.display();
}
```

图 8-21 Transaction 类

在图 8-21 的 Transaction 类中，数据成员包括交易编号和另外两个更复杂的成员——一个 InventoryItem 和一个 Salesperson。Transaction 类由这些其他类型的对象组成。这种组合关系被称为 "has-a" 关系，因为您可以做出诸如"一个 Transaction 包含一个 InventoryItem"和"一个 Transaction 包含一个 Salesperson"之类的陈述。图 8-22 显示了 Transaction 类与其包含的对象之间的关系。

![](img/931ae0131a3043a96531f0f62c6ccd8c_377_0.png)

图 8-22 包含 InventoryItem 和 Salesperson 的 Transaction 类

> 如果您正在设计一个类，却无法构造出使用 "has-a" 和 "is-a" 来描述类之间关系的合理句子，那么您可能不应该使用组合。例如，因为您会合理地说"一辆 Automobile 有一个 Engine"，所以考虑使用 Engine 类型的成员字段是合理的。如果"一个 'is a'"的短语似乎更合适，那么您可能需要考虑使用继承。例如，您不会说"一辆 Automobile 有一个 Convertible"。相反，您会说"一个 Convertible 是一辆 Automobile"。您将在第 10 章中学习继承。

图 8-21 中的 Transaction 构造函数接受五个参数。第一个用于设置交易编号，其他四个用作作为 Transaction 一部分的 InventoryItem 和 Salesperson 对象的 set 函数的参数。请注意图 8-21 中阴影语句中，Transaction 类的 itemSold 和 seller 成员可以访问其自身类的方法。当您创建 Transaction 类时，不必从头开始创建属于 InventoryItem 和 Salesperson 类的所有方法；相反，您是从预先存在的、可用的组件构建 Transaction 类。

图 8-23 显示了一个实例化 Transaction 对象的 main() 方法，图 8-24 显示了输出。发送到 Transaction 构造函数的每个参数都正确地发送到 Transaction 成员的字段。

```cpp
int main()
{
   Transaction aSale(1533, 988, 22.95, 312, "Patterson");
   aSale.display();
   return 0;
}
```

图 8-23 实例化 Transaction 对象的 main() 函数

![](img/931ae0131a3043a96531f0f62c6ccd8c_378_0.png)

图 8-24 图 8-23 程序的输出

> 当一个类由许多成员类组成时，使用包含类对象的语句可能会变成冗长的方法调用链。例如，Transaction 类可能包含 InventoryItem 类的一个成员对象。作为类一部分的 InventoryItem 对象，Inventory 类可能有一个返回价格的 getPrice() 方法。然后在图 8-23 的 main() 方法中，您可以编写如下语句：
>
> cout << aSale.getItemSold().getPrice();

## 当成员类包含非默认构造函数时使用组合

使用图 8-21 中的类实例化 Transaction 对象时，您实际上会按顺序实例化三个对象——一个 InventoryItem、一个 Salesperson 和一个 Transaction。两个成员对象按照它们在包含类中声明的顺序实例化，然后实例化 Transaction 类对象。在此示例中，成员对象（InventoryItem 和 Salesperson 对象）是使用其内置默认构造函数创建的，因为这两个类都不包含程序员编写的非默认构造函数。

您可以通过在每个类中放置一个默认构造函数并在每个构造函数中显示不同的消息，来验证组成 Transaction 类的三个类的构造函数被调用的顺序。

当包含类中使用的类只有非默认构造函数（即需要参数的构造函数）时，您必须用于实例化对象的语法会更复杂。当一个类包含只有非默认构造函数的其他类时，包含类的构造函数必须提供其成员构造函数所需的一切。

图 8-25 显示了包含非默认构造函数的修订版 InventoryItem 和 Salesperson 类。（这些类中构造后设置值的函数已被删除，以简化示例。）Transaction 类包含与图 8-21 中相同的字段，但其构造函数头已修订。在阴影标题中，您可以看到包含参数列表的一组括号后面跟着一个单冒号。冒号右侧的构造函数头部分是一个 **初始化列表**；它为成员对象提供构造函数所需的值。每个成员对象名称都列在冒号之后，并且每个都带有列出其构造函数参数的括号。item 和 pr 的值（来自 Transaction 参数列表）被传递给 itemSold 对象的 InventoryItem 构造函数，salesId 和 name 的值被传递给 seller 对象的 Salesperson 构造函数。图 8-26 显示了图 8-25 中的 main() 方法执行时的输出。

```cpp
#include<iostream>
#include<string>
using namespace std;
class InventoryItem
{
private:
    int stockNum;
    double price;
public:
    InventoryItem(int, double);
    void display();
};

InventoryItem::InventoryItem(int stkNum, double pr)
{
    stockNum = stkNum;
    price = pr;
}

void InventoryItem::display()
{
    cout << "Item #" << stockNum << " cost: $" <<
    price << endl;
}
```

图 8-25 使用具有需要构造函数参数的成员的 Transaction 类的程序（续）

```cpp
class Salesperson
{
    private:
        int idNum;
        string name;
    public:
        Salesperson(int, string);
        void display();
};
Salesperson::Salesperson(int id, string lastName)
{
    idNum = id;
    name = lastName;
}
void Salesperson::display()
{
    cout << "Salesperson #" << idNum << " " <<
        name << endl;
}
class Transaction
{
    private:
        int transNum;
        InventoryItem itemSold;
        Salesperson seller;
    public:
        Transaction(int, int, double, int, string);
        void display();
};
Transaction::Transaction(int num, int item, double pr,
                         int salesId, string name) : itemSold(item, pr),
                         seller(salesId, name)
{
    transNum = num;
}
void Transaction::display()
{
    cout << "Data for transaction #" << transNum << endl;
    itemSold.display();
    seller.display();
}
int main()
{
    Transaction aSale(247, 782, 44.77, 512, "Richardson");
    aSale.display();
    return 0;
}
```

