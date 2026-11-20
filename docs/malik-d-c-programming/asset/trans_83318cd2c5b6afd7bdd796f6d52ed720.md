

```cpp
private:
    int numberOfItems;   //variable to store the number of
                         //items in the dispenser
    int cost;            //variable to store the cost of an item
};
//**************************************************************
// Author: D. S. Malik
//
// Implementation file juiceMachineImp.cpp
// This file contains the definitions of the functions to
// implement the operations of the classes cashRegister and
// dispenserType.
//**************************************************************

#include <iostream>
#include "juiceMachine.h"

using namespace std;

int cashRegister::getCurrentBalance() const
{
    return cashOnHand;
}

void cashRegister::acceptAmount(int amountIn)
{
    cashOnHand = cashOnHand + amountIn;
}

cashRegister::cashRegister(int cashIn)
{
    if (cashIn > 0)
        cashOnHand = cashIn;
    else
        cashOnHand = 500;
}

int dispenserType::getNoOfItems() const
{
    return numberOfItems;
}

int dispenserType::getCost() const
{
    return cost;
}

void dispenserType::makeSale()
{
    numberOfItems--;
}

dispenserType::dispenserType(int setNoOfItems, int setCost)
{
    if (setNoOfItems >= 0)
        numberOfItems = setNoOfItems;
    else
        numberOfItems = 50;

    if (setCost > 0)
        cost = setCost;
    else
        cost = 50;
}
```

## 主程序

```cpp
/////////////////////////////////////////////////////////////
// Author: D.S. Malik
//
// This program uses the classes cashRegister and
// dispenserType to implement a juice machine.
/////////////////////////////////////////////////////////////

#include <iostream>
#include "juiceMachine.h"

using namespace std;

void showSelection();
void sellProduct(dispenserType& product,
                 cashRegister& pCounter);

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
            default:
                cout << "Invalid selection." << endl;
                } //end switch
            showSelection();
            cin >> choice;
        } //end while

    return 0;
} //end main

void showSelection()
{
    cout << "*** Welcome to Shelly's Juice Shop ***" << endl;
    cout << "To select an item, enter " << endl;
    cout << "1 for orange juice (50 cents)" << endl;
    cout << "2 for apple juice (65 cents)" << endl;
    cout << "3 for mango juice (80 cents)" << endl;
    cout << "4 for strawberry banana juice (85 cents)" << endl;
    cout << "9 to exit" << endl;
} //end showSelection

void sellProduct(dispenserType& product,
                 cashRegister& pCounter)
{
    int amount; //variable to hold the amount entered
    int amount2; //variable to hold the extra amount needed
    if (product.getNoOfItems() > 0) //if the dispenser is not
        //empty
    {
        cout << "Please deposit " << product.getCost()
             << " cents" << endl;
        cin >> amount;

        if (amount < product.getCost())
        {
            cout << "Please deposit another "
                 << product.getCost() - amount
                 << " cents";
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
}
cout << "*************************"
     << endl << endl;
}
else
   cout << "Sorry, this item is sold out." << endl;
}//end sellProduct
```

示例运行：在此示例运行中，用户输入被遮阴。

```
*** Welcome to Shelly's Juice Shop ***
To select an item, enter
1 for orange juice (50 cents)
2 for apple juice (65 cents)
3 for mango juice (80 cents)
4 for strawberry banana juice (85 cents)
9 to exit
1
Please deposit 50 cents
50
Collect your item at the bottom and enjoy.
*************************
*** Welcome to Shelly's Juice Shop ***
To select an item, enter
1 for orange juice (50 cents)
2 for apple juice (65 cents)
3 for mango juice (80 cents)
4 for strawberry banana juice (85 cents)
9 to exit
9
```

我们将类 cashRegister 和 dispenserType 的定义放在同一个头文件 juiceMachine.h 中。但是，您也可以将这些类的定义放在单独的头文件中，并在使用这些类的文件（例如这些类的实现文件和包含主程序的文件）中包含这些头文件。同样，您也可以为这些类创建单独的实现文件。本书配套网站包含这些头文件和实现文件。

## 快速复习

- 1. 类是固定数量组件的集合。
- 2. 类的组件称为类的成员。
- 3. 类的成员通过名称访问。
- 4. 在 C++ 中，class 是保留字。
- 5. 类的成员分为三类：private、protected 和 public。
- 6. `class` 的 `private` 成员在 `class` 外部不可直接访问。
- 7. `class` 的 `public` 成员在 `class` 外部可直接访问。
- 8. 默认情况下，`class` 的所有成员都是 `private`。
- 9. `public` 成员使用成员访问说明符 `public` 和冒号 : 进行声明。
- 10. `private` 成员使用成员访问说明符 `private` 和冒号 : 进行声明。
- 11. `class` 的成员可以是函数或变量。
- 12. 如果 `class` 的任何成员是函数，通常使用函数原型来声明它。
- 13. 如果 `class` 的任何成员是变量，则像声明其他变量一样声明它。
- 14. 在 `class` 的定义中，声明变量时不能对其进行初始化。
- 15. 如果 `class` 的成员函数的头部在末尾包含保留字 `const`，则称为常量函数。此外，`class` 的常量成员函数不能修改 `class` 的成员变量。
- 16. 在 `class` 的统一建模语言（UML）图中，顶部框包含 `class` 的名称。中间框包含成员变量及其数据类型。最后一个框包含成员函数名称、参数列表和函数的返回类型。成员前面的 +（加号）表示该成员是 `public` 成员。成员前面的 -（减号）表示这是 `private` 成员。成员名称前的 # 符号表示该成员是 `protected` 成员。
- 17. 在 C++ 中，`class` 是一个定义。`class` 本身不分配内存；在声明 `class` 变量时分配内存。
- 18. 在 C++ 中，`class` 变量称为 `class` 对象、`class` 实例，或者简称 `objects`。
- 19. `class` 成员通过 `class` 变量名、点运算符 (.) 和成员名来访问。
- 20. 对 `class` 的唯一内置操作是赋值和成员选择。
- 21. 作为函数参数，类可以按值传递或按引用传递。
- 22. 函数可以返回类类型的值。例如，函数可以返回 `clockType` 类型的值。
- 23. 任何使用 `class` 的程序（或软件）都称为 `class` 的客户端。
- 24. 修改 `class` 成员变量值的成员函数称为修改器函数。
- 25. 仅访问（即不修改）`class` 成员变量值的成员函数称为访问器函数。
- 26. `class` 的常量成员函数只能调用 `class` 的其他常量成员函数。

