

```cpp
UserInterface::UserInterface()
{
}
//**************************************************************
void UserInterface::InputClosetAndFuel()
{
    float closet;
    float fuel;
    cout << "Enter the closet weight and the gallons of fuel"
         << endl;
    cin >> closet >> fuel;
    plane.SetClosetAndFuel(closet, fuel);
}
//**************************************************************
void UserInterface::InputCrew()
{
    string first;
    string last;
    float weight;
    cout << "Enter first name, last name, weight of crew member" << endl;
    cin >> first >> last >> weight;
    Name name(first, " ", last);
    plane.InsertCrew(name, weight);
}
//**************************************************************
void UserInterface::InputPassenger()
{
    string first;
    string last;
    float weight;
    float baggage;
    int rowNo;
    cout << "Enter first name, last name of passenger, " << endl;
         << "passenger's weight, and weight of luggage." << endl;
    cin >> first >> last >> weight >> baggage;
    cout << "Enter row number" << endl;
    cin >> rowNo;
    Name name(first, " ", last);
    plane.InsertPassenger(name, weight, baggage, rowNo);
}
//**************************************************************
```

```cpp
void UserInterface::CloseDoors(ofstream& outFile)
{
    float weight = plane.GetTotalWeight();
    cout << "Weight: " << weight << endl;
    float CoG = plane.GetCenterOfGravity();
    cout << "Center of Gravity: " << CoG << endl;
    if (weight > 14440)
        throw TooHeavy();
    else if (CoG <= 307 && CoG <= 321)
        throw CoGWrong();
    else
        plane.WriteNamesOnBoard(outFile);
}
```

测试：我们现在必须编写一个测试驱动程序来启动所有这些活动。驱动程序需要提示并输入机组人员数量和乘客数量。必须告诉登机口代理输入油舱和燃油、机组人员以及乘客，然后关闭舱门。所有这些任务都必须在 try-catch 结构中完成。请记住，有三种可能的异常：RowOverflow、TooHeavy 和 CoGWrong。主驱动程序中的处理程序如下所示：

```cpp
#include <iostream>
#include "UserInterface.h"
#include <fstream>
using namespace std;
int main()
{
    UserInterface gateAgent;
    ofstream outFile;
    int crew; // Number of crew members
    int passengers; // Number of passengers
    outFile.open("PassengerList");
    cout << "Enter number of crew members" << endl;
    cin >> crew;
    cout << "Enter number of passengers" << endl;
    cin >> passengers;
    try
    {
        gateAgent.InputClosetAndFuel();
        for (int number = 1; number <= crew; number++)
            gateAgent.InputCrew();
        for (int number = 1; number <= passengers; number++)
            gateAgent.InputPassenger();
        gateAgent.CloseDoors(outFile);
    }
    catch (TooHeavy)
    {
        cout << "Cancel flight: Weight is too heavy" << endl;
    }
    catch (CoGWrong)
    {
       cout << "Cancel flight: Center of Gravity is wrong " << endl;
    }
    catch (RowOverflow)
    {
       cout << "Too many passengers assigned to one row" << endl;
    }
    return 0;
}
```

以下是所有参数均可接受且未抛出任何异常的运行输出：

![](img/bd41361c8cd4e736eeb035c1237fbe0f_1159_0.png)

## 测试与调试

使用模板时，重要的是要记住，生成的模板函数或模板类将成为普通函数或类，并受到所有通常的语法和语义规则的约束。

测试模板函数或模板类的一种方法是，先从非模板版本开始，使用特定数据类型（如 int 或您需要的任何最合适的类型）。应用我们在前几章中为算法和类概述的常规测试策略。在记录并纠正所有错误后，将函数或类转换为模板化形式，并通过提供不同的数据类型作为模板参数继续测试。

另一种方法是从模板化类开始，但最初将其特化为您确信正确的类型，例如 int 或 string。在模板中查找错误时，如果错误实际上位于其类型参数指定的类中，这会非常令人沮丧。一旦您确信模板对这种类型工作正常，就应该针对您预计将与其一起使用的一系列类进行测试。

处理异常的程序必须经过测试，以确保异常被适当地生成，然后被正确地处理。必须包括测试用例来引发异常，并指定处理异常的预期结果。

问题解决案例研究程序有三个异常：

- 1. 分配给一行的人数超过两人。
- 2. 装载的飞机太重，无法起飞。
- 3. 重心超出可接受范围。

测试这三种情况至少需要四次运行：(1) 将三个人分配给一行；(2) 飞机太重；(3) 重心过低；(4) 重心过高。您需要在案例研究后续练习中创建支持这四种情况的测试数据。

## 测试与调试提示

- 1. 在声明模板参数时，例如

```
template<class ItemType>
```

请记住使用关键字 class（或 typename）。但是，实例化模板时使用的模板参数不需要是 C++ 类的名称。允许使用任何数据类型，无论是内置的还是用户定义的。

- 2. 在本书讨论的受限形式中，模板参数是数据类型名称，而不是变量名或表达式。

- 3. 模板函数通常使用隐式模板参数调用，但模板类必须使用显式模板参数。

- 4. 与非模板函数一样，如果模板函数定义在物理位置上位于调用函数的代码之后，则函数原型（前向声明）必须位于调用代码之前。

- 5. 对于模板类，成员函数定义必须与客户端代码一起编译，而不是独立编译。一种策略是将类模板和成员函数定义分组到单个文件（**.h** 文件）中。另一种策略是将类模板放入 **.h** 文件，将成员函数定义放入 **.cpp** 文件，并让 **.h** 文件包含 **.cpp** 文件。在后一种方法中，如果您使用 IDE，请不要将此 **.cpp** 文件列入您的“项目”中。相反，仅将客户端代码文件包含在项目中。

- 6. 避免使用内置类型作为异常类型。抛出用户定义的类或结构体的对象，其名称应暗示错误或异常事件的性质。

- 7. 如果 BadData 是异常类的名称，请务必通过编写

throw BadData(); // Throw a constructed object

来抛出该类的对象，而不是

throw BadData; // Syntax error

- 8. 确保捕获所有异常。未捕获的异常会导致程序终止并显示模糊的错误消息。最佳做法是在最接近异常来源且可以正确处理的位置捕获异常。

## 摘要

C++ 模板是实现泛型数据类型和算法的一种强大且方便的机制。使用类模板，我们可以定义一整套仅在内部数据表示的数据类型方面有所不同的类类型。使用函数模板，我们可以定义一整套函数，这些函数仅在它们操作的项目的数据类型方面有所不同。

模板通过将模板参数放在类或函数名称旁边的尖括号中来实例化。在本章所示的示例中，模板参数是数据类型的名称，而不是变量名或表达式。编译器随后通过替换生成新函数或类。

