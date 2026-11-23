
输出此消息。成员函数 center 调用 erase 和 draw 函数来擦除并重新绘制中心处的图形。由于你只有 erase 和 draw 的桩函数，center 不会执行任何“居中”操作，而是会调用成员函数 erase 和 draw。还要在成员函数 center 中添加一条输出消息，声明正在调用 center。成员函数不应接受任何参数。

此项目包含三个部分：

- a. 编写不使用虚函数的类定义。编译并测试。
- b. 将基类成员函数设为虚函数。编译并测试。
- c. 解释结果的差异。

在实际示例中，你需要用执行实际绘制的代码替换每个这些成员函数的定义。在编程项目 8 中你会被要求这样做。

为所有测试使用以下 main 函数：

```
//This program tests Programming Project 7.
#include <iostream>
#include "figure.h"
#include "rectangle.h"
#include "triangle.h"
using std::cout;
int main( )
{
    Triangle tri;
    tri.draw( );
    cout << "\nDerived class Triangle object calling center( ).\n";
    tri.center( ); //Calls draw and center
    Rectangle rect;
    rect.draw( );
    cout << "\nDerived class Rectangle object calling center( ).\n";
    rect.center( ); //Calls draw and center
    return 0;
}
```

## 8. 充实编程项目 7。为各种构造函数以及成员函数 Figure::center、Figure::draw、Figure::erase、Triangle::draw、Triangle::erase、Rectangle::draw 和 Rectangle::erase 提供新定义，使 draw 函数通过在合适位置放置字符 ‘*’ 来在屏幕上实际绘制图形。对于 erase 函数，你可以简单地清除屏幕（通过输出空行或做一些更复杂的操作）。此问题有很多细节，你需要自行决定其中的一些细节。

## 9. 银行有多种不同类型的账户，通常与诸如取款等交易相关的费用有不同的规则。客户可以在账户之间转账，并承担从一个账户提取资金所涉及的相应费用。

编写一个程序，包含一个银行账户基类和两个派生类（如下所述），代表具有不同取款规则的账户。还要编写一个函数，将资金从一个账户（任意类型）转移到另一个账户。转账是从一个账户取款并存入另一个账户。由于转账可以随时使用任意类型的账户进行，因此类中的 withdraw 函数必须是虚函数。编写一个主程序，创建三个账户（每个类一个）并测试转账函数。

对于这些类，创建一个名为 BankAccount 的基类，其数据成员包括所有者姓名（字符串）和账户余额（double）。包含成员函数 deposit 和 withdraw（每个都以 double 作为金额参数）以及访问器函数 getName 和 getBalance。deposit 会将金额添加到余额中（假设金额非负），withdraw 会从余额中减去金额（假设金额非负且小于或等于余额）。还要创建一个名为 MoneyMarketAccount 的派生类，它从 BankAccount 派生。在 MoneyMarketAccount 中，用户在给定时间段内有两次免费取款机会（本问题无需考虑时间）。免费取款用完后，每次取款会从余额中扣除 1.50 美元的取款费用。因此，该类必须有一个数据成员来跟踪取款次数。它还必须重写 withdraw 的定义。最后，创建一个名为 CDAccount 的类（用于模拟定期存单），它从 BankAccount 派生，除了姓名和余额外，还具有利率。定期存单对提前取款会收取罚金。假设提取资金（任何金额）会产生相当于账户年利息 25% 的罚金。假设提取的金额加上罚金会从账户余额中扣除。同样，withdraw 函数必须重写基类中的函数。对于所有三个类，withdraw 函数应返回一个整数以指示状态（要么是 ok，要么是余额不足无法取款）。出于此练习的目的，无需担心这些账户的其他函数和属性（例如何时以及如何支付利息）。

## 10. 射频识别（RFID）芯片是可放置在产品上的小型标签。它们的行为类似于无线条形码，可以向接收器无线广播识别号。RFID 芯片的一个应用是用于辅助货物运输的物流。考虑一个装满物品的集装箱。如果没有 RFID 芯片，人工必须手动清点集装箱中所有物品以核实内容。在集装箱上附加 RFID 芯片后，该芯片可以在无需人工干预的情况下，向人类电子广播集装箱的确切内容。

为模拟此应用，编写一个名为 ShippingContainer 的基类，其整数数据成员为集装箱 ID 号。包含用于设置和访问 ID 号的成员函数。添加一个名为 getManifest 的虚函数，它返回一个空字符串。此函数的目的是返回集装箱的内容。

创建一个名为 ManualShippingContainer 的派生类，代表手动清点集装箱的方法。在此方法中，人类只需附加一段描述集装箱中所有内容的文本。例如，描述可能是“4 箱苹果。10 箱梨。”添加一个 string 类型的新类变量来存储清单。添加一个名为 setManifest 的函数来设置此字符串。重写 getManifest 函数，使其返回此字符串。

创建第二个名为 RFIDShippingContainer 的派生类，代表使用 RFID 方法清点集装箱。为了模拟 RFID 芯片会计算的内容，创建一个 add 函数来模拟向集装箱添加物品。该类应使用你选择的数据结构存储所有添加的物品（作为字符串）及其数量。例如，如果 add 函数被调用三次，如下所示：

```
rfidContainer.add("crate of pears"); // Add one crate of pears
rfidContainer.add("crate of apples"); // Add one crate of apples
rfidContainer.add("crate of pears"); // Add one crate of pears
```

此时，数据结构应存储两个物品的列表：crate of apples 和 crate of pears。苹果的数量为 1，梨的数量为 2。重写 getManifest 函数，使其返回通过遍历物品列表构建的所有物品字符串。在上述示例中，返回的字符串将是“2 crate of pears. 1 crate of apples。”

最后，编写一个主程序，创建一个指向六个 ShippingContainer 对象的指针数组。用三个 ManualShippingContainer 对象和三个 RFIDShippingContainer 对象实例化该数组。对于 ManualShippingContainer 对象，你需要调用 setManifest 来设置内容。对于 RFIDShippingContainer 对象，你需要调用 add 来设置内容（虽然在实际情况中，集装箱的内容会通过 RFID 芯片自行“添加”，而无需人工输入）。最后，编写一个循环，遍历所有 ShippingContainer 指针，并输出每个对象的清单及其集装箱 ID。

这是集装箱接收者希望看到的输出。

你可能需要将整数转换为字符串。一种简单的方法如下所示：

```
#include <sstream>
string intToString(int i)
{
    stringstream converter;
    converter << i;
    return converter.str();
}
```

## 11. 此编程项目的目标是创建一个简单的二维捕食者-猎物模拟。在此模拟中，猎物是蚂蚁，捕食者是涂鸦虫。这些生物生活在一个由 20 × 20 单元格网格组成的世界中。同一时间，一个单元格只能容纳一个生物。网格是封闭的，因此生物不允许移出世界边缘。时间以时间步模拟。每个生物在每个时间步执行某个操作。

蚂蚁的行为遵循以下模型：

- 移动。每个时间步，随机尝试向上、下、左或右移动。如果所选方向的相邻单元格被占用，或者移动会使蚂蚁移出网格，则蚂蚁停留在当前单元格。

- 繁殖。如果一只蚂蚁存活了三个时间步，则在时间步结束时（即移动之后）该蚂蚁会繁殖。这通过在相邻单元格（上、下、左或右）中创建一只新蚂蚁来模拟，前提是该单元格为空。如果没有可用的空单元格，则不发生繁殖。一旦产生后代，蚂蚁在再经过三个时间步之前不能再次产生后代。

涂鸦虫的行为遵循以下模型：

- 移动。每个时间步，如果存在相邻的蚂蚁（上、下、左或右），则涂鸦虫会移动到该单元格并吃掉蚂蚁。否则，涂鸦虫遵循与蚂蚁相同的规则移动。请注意，涂鸦虫不能吃掉其他涂鸦虫。

- 繁殖。如果一只涂鸦虫存活了八个时间步，则在时间步结束时它会以与蚂蚁相同的方式产生一只新的涂鸦虫。

- 饿死。如果一只涂鸦虫在过去三个时间步内没有吃掉蚂蚁，则在第三个时间步结束时它会饿死。然后应将涂鸦虫从单元格网格中移除。
