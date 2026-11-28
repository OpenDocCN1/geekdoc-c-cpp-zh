

## 13. 工资对象数组

设计一个 `PayRoll` 类，该类具有用于存储员工时薪和工作小时数的数据成员。编写一个包含七个 `PayRoll` 对象数组的程序。程序应从文件中读取每位员工的工作小时数和时薪，并调用类函数将此信息存储在相应的对象中。然后，它应针对每个对象调用一次类函数，以返回员工的总工资，以便显示此信息。可用于测试此程序的示例数据可在 `payroll.dat` 文件中找到。

## 14. 饮料机模拟器

创建一个模拟和管理软饮料机的类。每种饮料类型的信息应存储在一个结构中，该结构具有数据成员，用于保存饮料名称、饮料价格以及机器中当前该类型饮料的数量。

该类应包含五个此类结构的数组，并用以下数据初始化。

| 饮料名称 | 成本 | 机器中的数量 |
| :--- | :--- | :--- |
| Cola | 1.00 | 20 |
| Root beer | 1.00 | 20 |
| Orange soda | 1.00 | 20 |
| Grape soda | 1.00 | 20 |
| Bottled water | 1.50 | 20 |

该类应具有两个公共成员函数，`displayChoices`（显示饮料名称和价格的菜单）和 `buyDrink`（处理销售）。该类还应至少有两个私有成员函数，`inputMoney`，由 `buyDrink` 调用以接受、验证并返回（给 `buyDrink`）输入的金额，以及 `dailyReport`，由析构函数调用以报告一天结束时机器中每种饮料类型剩余的数量以及收集了多少钱。您可以使用其他函数来使程序更加模块化。

使用该类的客户端程序应有一个主处理循环，它调用 `displayChoices` 类成员函数，并允许顾客选择饮料或退出程序。如果顾客选择了一种饮料，则调用 `buyDrink` 类成员函数来处理实际销售。此函数应传递顾客的饮料选择。`buyDrink` 函数应执行以下操作：

- 调用 `inputMoney` 函数，将顾客的饮料选择传递给它。
- 如果顾客不再希望购买，则退还所有输入的钱。
- 如果机器中已没有所需的汽水，则显示适当的“售完”消息并退还所有输入的钱。
- 如果机器中有该汽水并且输入了足够的钱，则通过更新现有数量和已收金额信息、计算应退还给顾客的任何找零以及交付汽水来完成销售。最后一个操作可以通过打印适当的“这是您的饮料”消息来模拟。

*输入验证：* 仅接受有效的菜单选择。如果插入的钱少于所选饮料的价格，则不交付饮料。

## 15. 箱管理器类

设计并编写一个面向对象的程序，用于管理仓库中的库存箱。为此，您将使用两个类：InvBin 和 BinManager。InvBin 类保存关于单个箱的信息。BinManager 类将拥有并管理一个 InvBin 对象数组。以下是 InvBin 和 BinManager 类声明应有的骨架：

```
class InvBin
{
    private:
        string description;    // Item name
        int qty;               // Quantity of items
                             // in this bin

    public:
        InvBin (string d = "empty", int q = 0)  // 2-parameter constructor
        {  description = d;  qty = q; }         // with default values

        // It will also have the following public member functions. They
        // will be used by the BinManager class, not the client program.
        void setDescription(string d)
        string getDescription()
        void setQty(int q)
        int getQty( )
};

class BinManager
{
    private:
        InvBin bin[30];      // Array of InvBin objects
        int numBins;         // Number of bins
                             // currently in use

    public:
        BinManager()         // Default constructor
        {  numBins = 0;  }

        BinManager(int size, string d[], int q[])  // 3-parameter constructor
        {  // Receives number of bins in use and parallel arrays of item names
           // and quantities. Uses this info. to store values in the elements
           // of the bin array. Remember, these elements are InvBin objects.
        }

        // The class will also have the following public member functions:
        string getDescription(int index)   // Returns name of one item
        int getQuantity(int index)         // Returns qty of one item
        bool addParts(int binIndex, int q) // These return true if the
        bool removeParts(int binIndex, int q) // action was done and false
                                             // if it could not be done--
                                             // see validation information
};
```

### 客户端程序

创建这两个类后，编写一个菜单驱动的客户端程序，使用 `BinManager` 对象来管理其仓库箱。它应初始化为使用 9 个箱，保存以下物品描述和数量。物品将存储的箱索引也在此显示。

- 1. 普通钳子 25
- 2. 尖嘴钳 5
- 3. 螺丝刀 25
- 4. 十字螺丝刀 6
- 5. 大扳手 7
- 6. 小扳手 18
- 7. 电钻 51
- 8. 无线电钻 16
- 9. 手锯 12

模块化客户端程序应具有显示菜单、获取和验证用户选择以及执行必要活动以处理该选择的功能。这包括向箱中添加物品、从箱中移除物品以及显示所有箱的报告。考虑 `displayReport` 客户端函数需要向 `BinManager` 对象发出哪些调用来创建此报告。当用户从菜单中选择“退出”选项时，程序应最后一次调用其 `displayReport` 函数以显示最终箱信息。所有 I/O 都应在客户端类中完成。`BinManager` 类仅接受信息，保持 `InvBin` 对象数组为最新状态，并将信息返回给客户端程序。

*`BinManager` 类中的输入验证：* 类函数不应接受小于 1 的数字作为添加或从箱中移除的零件数量。它们也不应允许用户从箱中移除比其当前持有的更多物品。

## 小组项目

## 16. 井字棋游戏

编写一个模块化程序，允许两名玩家玩井字棋游戏。使用一个具有 3 行和 3 列的二维 `char` 数组作为游戏板。数组的每个元素应初始化为星号 (*)。程序应显示初始板配置，然后启动一个循环，执行以下操作：

- 允许玩家 1 通过输入行号和列号在板上选择一个位置放置 X。然后用 X 替换所选位置的星号 (*) 重新显示板。
- 如果尚无获胜者且板尚未填满，则允许玩家 2 通过输入行号和列号在板上选择一个位置放置 O。然后用 O 替换所选位置的星号 (*) 重新显示板。

循环应持续进行，直到一名玩家获胜或出现平局，然后显示一条消息，指明谁获胜，或报告出现了平局。

- 当游戏板上某一行、某一列或某一对角线上有三个 X 时，玩家 1 获胜。
- 当游戏板上某一行、某一列或某一对角线上有三个 O 时，玩家 2 获胜。
- 当板上的所有位置都已填满但没有获胜者时，发生平局。

*输入验证：* 仅允许输入合法的移动。行必须是 1、2 或 3。列必须是 1、2 或 3。输入的 (行, 列) 位置当前必须为空（即，仍然带有星号 (*)）。

