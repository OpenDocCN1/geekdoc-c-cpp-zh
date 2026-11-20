

这段讨论转化为以下算法：

- 向客户显示选择菜单。
- 获取选择。
- 如果选择有效且对应的出货器非空，则出售产品。

我们将此程序分为三个函数：showSelection、sellProduct 和 main。

## showSelection

此函数显示帮助用户选择并购买产品所需的信息。函数 showSelection 的定义如下：

```cpp
void showSelection ()
{
    cout << "*** Welcome to Shelly's Juice Shop ***" << endl;
    cout << "To select an item, enter " << endl;
    cout << "1 for orange juice (50 cents)" << endl;
    cout << "2 for apple juice (65 cents)" << endl;
    cout << "3 for mango juice (80 cents)" << endl;
    cout << "4 for strawberry banana juice (85 cents)" << endl;
    cout << "9 to exit" << endl;
}//end showSelection
```

## sellProduct

此函数尝试出售客户选择的产品。因此，它必须能够访问持有该产品的出货器。该函数首先要做的是检查持有该产品的出货器是否为空。如果出货器为空，函数会通知客户该产品已售完。如果出货器不为空，它会提示用户存入购买产品所需的金额。

如果用户存入的钱不足以购买产品，sellProduct 会告诉用户还需存入多少金额。如果用户两次尝试均未存入足够的钱来购买产品，函数会直接退还钱款。（本章末尾的编程练习 13 要求你修改函数 sellProduct 的定义，使其在用户未存入足够购买产品的金额之前，一直要求用户输入额外金额。）如果用户存入的金额足够，它会接受钱款并出售产品。出售产品意味着将出货器中的物品数量减 1，并通过添加产品成本来更新收银机中的金额。（因为本程序不退还客户存入的多余金额，收银机会通过添加用户输入的金额来更新。）

从这段讨论可以清楚地看出，函数 sellProduct 必须能够访问持有产品的出货器（以将出货器中的物品数量减 1 并显示物品成本）以及收银机（以更新现金）。因此，此函数有两个参数：一个对应出货器，另一个对应收银机。此外，两个参数都必须是引用。

在伪代码中，此函数的算法如下：

- 如果出货器不为空，
  - 显示并提示客户输入物品的成本。
  - 获取客户输入的金额。
  - 如果客户输入的金额小于产品的成本，
    - 显示并提示客户输入额外金额。
    - 计算客户输入的总金额。
  - 如果客户输入的金额至少等于产品的成本，
    - 通过添加用户输入的金额来更新收银机中的金额。
    - 出售产品——即，将出货器中的物品数量减 1。
    - 显示适当的消息。
  - 如果用户输入的金额小于物品的成本，退还金额。
- 如果出货器为空，告诉用户该产品已售完。

函数 sellProduct 的定义如下：

```cpp
void sellProduct(dispenserType& product,
                 cashRegister& pCounter)
{
   int amount; //variable to hold the amount entered
   int amount2; //variable to hold the extra amount needed
   if (product.getNoOfItems() > 0) //if the dispenser is not
      //empty
   {
      cout << "Please deposit " << product.getCost()
           << " cents." << endl;
      cin >> amount;

      if (amount < product.getCost())
      {
         cout << "Please deposit another "
              << product.getCost() - amount
              << " cents." << endl;
         cin >> amount2;
         amount = amount + amount2;
      }

      if (amount >= product.getCost())
      {
          pCounter.acceptAmount(amount);
          product.makeSale();
          cout << "Collect your item at the bottom and "
               << "enjoy." << endl;
      }
      else
          cout << "The amount is not enough. "
               << "Collect what you deposited." << endl;
      cout << "******************************************"
           << endl << endl;
   }
   else
       cout << "Sorry, this item is sold out." << endl;
} //end sellProduct
```

现在我们已经描述了函数 showSelection 和 sellProduct，接下来描述函数 main。

## main

函数 main 的算法如下：

- 创建收银机——即，声明类型为 cashRegister 的对象。
- 创建四个出货器——即，声明四个类型为 dispenserType 的对象并初始化这些对象。例如，语句 `dispenserType orange(100, 50);` 创建一个名为 orange 的出货器对象，用于存放果汁。出货器中的物品数量为 100，物品成本为 50 美分。
- 根据需要声明其他变量。
- 显示选择；调用函数 showSelection。
- 获取选择。
- 当未完成（选择 9 退出程序）时，
  - 出售产品；调用函数 sellProduct。
  - 显示选择；调用函数 showSelection。
  - 获取选择。

函数 main 的定义如下：

```cpp
int main()
{
    cashRegister counter;
    dispenserType orange(100, 50);
    dispenserType apple(100, 65);
    dispenserType mango(75, 80);
    dispenserType strawberryBanana(100, 85);

    int choice; //variable to hold the selection

    showSelection();
    cin >> choice;

    while (choice != 9)
    {
       switch (choice)
       {
       case 1:
          sellProduct(orange, counter);
          break;
       case 2:
          sellProduct(apple, counter);
          break;
       case 3:
          sellProduct(mango, counter);
          break;
       case 4:
          sellProduct(strawberryBanana, counter);
          break;
       default :
          cout << "Invalid selection." << endl;
       }//end switch

       showSelection();
       cin >> choice;
    }//end while

    return 0;
}//end main
```

## 完整程序清单

在前面的章节中，我们设计了用于实现收银机和出货器的类，以实现一台果汁机。在本节中，为了完整起见，我们给出了实现果汁机的类、实现文件和用户程序的完整定义。

```cpp
//********************************************************************
// Author: D.S. Malik
//
// class cashRegister
// This class specifies the members to implement a cash
// register.
//********************************************************************

class cashRegister
{
public:
    int getCurrentBalance() const;
    //Function to show the current amount in the cash
    //register.
    //Postcondition: The value of cashOnHand is returned.

    void acceptAmount(int amountIn);
    //Function to receive the amount deposited by
    //the customer and update the amount in the register.
    //Postcondition: cashOnHand = cashOnHand + amountIn;

    cashRegister(int cashIn = 500);
    //Constructor
    //Sets the cash in the register to a specific amount.
    //Postcondition: If no value is specified when the
    // object is declared, the default value
    // assigned to cashOnHand is 500.

private:
    int cashOnHand; //variable to store the cash
    //in the register
};
```

```cpp
*****************************************************************
// Author: D.S. Malik
//
// class dispenserType
// This class specifies the members to implement a dispenser.
*****************************************************************

class dispenserType
{
public:
    int getNoOfItems() const;
    //Function to show the number of items in the machine.
    //Postcondition: The value of numberOfItems is returned.

    int getCost() const;
    //Function to show the cost of the item.
    //Postcondition: The value of cost is returned.

    void makeSale();
    //Function to reduce the number of items by 1.
    //Postcondition: numberOfItems--;

    dispenserType(int setNoOfItems = 50, int setCost = 50);
    //Constructor
    //Sets the cost and number of items in the dispenser
    //to the values specified by the user.
    //Postcondition: numberOfItems = setNoOfItems;
    // cost = setCost;
    // If no value is specified for a
    // parameter, then its default value is
    // assigned to the corresponding member variable.
};
```

