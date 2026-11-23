

现在，假设程序中有一个 CarFactory 对象。当程序中的代码（例如汽车经销商）想要一辆新车时，它会在 CarFactory 对象上调用 buildCar()。根据该汽车工厂到底是 ToyotaFactory 还是 FordFactory，代码会得到一辆 Toyota 或一辆 Ford。图 29-4 显示了使用 ToyotaFactory 的汽车经销商程序中的对象。

![](img/54b594caaf7430c479dc1b5dd490a4e6_1027_0.png)

图 29-5 显示了同一个程序，但使用 FordFactory 而不是 ToyotaFactory。请注意，CarDealer 对象及其与工厂的关系保持不变。

![](img/54b594caaf7430c479dc1b5dd490a4e6_1027_1.png)

本示例演示了主要优点：您可以将多态性与工厂一起使用。当您向汽车工厂请求一辆车时，您可能不知道它是 Toyota 工厂还是 Ford 工厂，但无论哪种情况，它都会给您一辆可以驾驶的 Car。这种方法可以构建易于扩展的程序；只需更改工厂实例，即可让程序使用完全不同的一组对象和类。

## 工厂的实现

使用工厂的一个原因是，您想要创建的对象的类型取决于某些条件。例如，如果您是一位需要立即购车的经销商，您可能希望将订单下给请求数量最少的工厂，而不论您最终得到的是 Toyota 还是 Ford。以下实现展示了如何在 C++ 中编写此类工厂。

首先需要的是汽车的类层次结构。为了保持示例简单，Car 类仅包含一个返回汽车描述的抽象方法。以下示例中还定义了 Car 的两个子类：

```
#include <iostream>

class Car
{
public:
    virtual void info() = 0;
};

class Ford : public Car
{
    public:
        virtual void info() { std::cout << "Ford" << std::endl; }
};
class Toyota : public Car
{
    public:
        virtual void info() { std::cout << "Toyota" << std::endl; }
};
```

代码片段来自 CarFactory/Car.h

CarFactory 基类稍微有趣一些。每个工厂都会跟踪生产中的汽车数量。当调用公共 requestCar() 方法时，工厂中生产中的汽车数量会加一，并且调用纯虚函数 createCar() 方法会返回一辆新车。其思想是，各个工厂将重写 createCar() 以返回适当类型的汽车。CarFactory 本身实现了 requestCar()，负责更新生产中的汽车数量。CarFactory 还提供一个公共方法来查询每个工厂正在生产的汽车数量。

CarFactory 类及其子类的类定义如下所示：

![](img/54b594caaf7430c479dc1b5dd490a4e6_1028_0.png)

```
#include "Car.h"
class CarFactory
{
    public:
        CarFactory();
        Car* requestCar();
        int getNumCarsInProduction() const;
    protected:
        virtual Car* createCar() = 0;
    private:
        int mNumCarsInProduction;
};
class FordFactory : public CarFactory
{
    protected:
        virtual Car* createCar();
};
class ToyotaFactory : public CarFactory
{
    protected:
        virtual Car* createCar();
};
```

代码片段来自 CarFactory/CarFactory.h

如您所见，子类只需重写 createCar() 以返回其生产的特定类型的汽车。CarFactory 层次结构的实现如下：

```
#include "CarFactory.h"
// Initialize the count to zero when the factory is created.
CarFactory::CarFactory() : mNumCarsInProduction(0) {}
// Increment the number of cars in production and return the new car.
Car* CarFactory::requestCar()
{
    mNumCarsInProduction++;
    return createCar();
}

int CarFactory::getNumCarsInProduction() const
{
    return mNumCarsInProduction;
}

Car* FordFactory::createCar()
{
    return new Ford();
}

Car* ToyotaFactory::createCar()
{
    return new Toyota();
}
```

代码片段来自 CarFactory/CarFactory.cpp

本示例中使用的实现方法称为 *抽象工厂*，因为所创建对象的类型取决于正在使用的工厂类的哪个 *具体子类*。类似的模式可以在单个类中实现，而不是类层次结构。在这种情况下，单个 `create()` 方法接受一个类型或字符串参数，并根据该参数决定创建哪个对象。例如，`CarFactory` 对象将提供一个 `buildCar()` 方法，该方法接受表示汽车类型的字符串并构建相应类型。Microsoft MFC 库使用了这种概念。MFC 有一个名为 `CRunTimeClass::CreateObject()` 的函数，它接受一个参数，即要创建对象的类名的字符串。`CreateObject()` 方法以二进制形式编译到 MFC 库中，但尽管如此，由于工厂模式，它仍然能够创建在库编译时未知类型的对象。

> 工厂方法是实现虚拟构造函数的一种方式：即创建不同类型对象的方法。例如，`buildCar()` 方法会创建 Toyota 和 Ford，具体取决于调用它的具体工厂对象。

## 使用工厂

使用工厂的最简单方法是实例化它并调用相应的方法，如以下代码所示：

```
ToyotaFactory myFactory;
Car* myCar = myFactory.requestCar();
```

一个更有趣的示例利用虚拟构造函数的思想，在生产中汽车数量最少的工厂中构建一辆车。为此，您需要一个查看多个工厂并选择最不繁忙工厂的函数，例如以下函数：

![](img/54b594caaf7430c479dc1b5dd490a4e6_1030_0.png)

```
shared_ptr<CarFactory> getLeastBusyFactory(
    const vector<shared_ptr<CarFactory>>& inFactories)
{
    if (inFactories.size() == 0)
        return nullptr;
    shared_ptr<CarFactory> bestSoFar = inFactories[0];
    for (size_t i = 1; i < inFactories.size(); ++i) {
        if (inFactories[i]->getNumCarsInProduction() <
            bestSoFar->getNumCarsInProduction()) {
            bestSoFar = inFactories[i];
        }
    }
    return bestSoFar;
}
```

代码片段来自 CarFactory/CarFactoryTest.cpp

以下代码利用此函数从当前最不繁忙的工厂构建 10 辆汽车，无论它们是什么品牌。

![](img/54b594caaf7430c479dc1b5dd490a4e6_1030_1.png)

```
vector<shared_ptr<CarFactory>> factories;
// Create 3 Ford Factories and 1 Toyota factory.
auto factory1 = make_shared<FordFactory>();
auto factory2 = make_shared<FordFactory>();
auto factory3 = make_shared<FordFactory>();
auto factory4 = make_shared<ToyotaFactory>();
// To get more interesting results, preorder some cars.
factory1->requestCar();
factory2->requestCar();
factory2->requestCar();
factory4->requestCar();
// Add factories to a vector.
factories.push_back(factory1);
factories.push_back(factory2);
factories.push_back(factory3);
factories.push_back(factory4);
// Build 10 cars from the least busy factory.
for (size_t i = 0; i < 10; ++i) {
    shared_ptr<CarFactory> currentFactory = getLeastBusyFactory(factories);
    shared_ptr<Car> theCar(currentFactory->requestCar());
    theCar->info();
}
```

代码片段来自 CarFactory/CarFactoryTest.cpp

执行时，程序将打印出每辆生产汽车的品牌：

```
Ford
Ford
Toyota
Ford
Ford
Ford
Toyota
Ford
Ford
```

结果相当可预测，因为循环实际上以轮询方式遍历工厂。但是，可以想象一个场景，即多个经销商正在请求汽车，而每个工厂的当前状态并不那么可预测。

## 工厂的其他用途

您还可以将工厂模式用于不仅仅是模拟现实世界的工厂。例如，考虑一个文字处理器，您希望支持不同语言的文档，每个文档使用一种语言。文字处理器中有许多方面，文档语言的选择需要不同的支持：文档中使用的字符集（是否需要带重音的字符）、拼写检查器、同义词词典以及文档的显示方式，仅举几例。您可以使用工厂来设计一个简洁的文字处理器，方法是编写一个抽象 LanguageFactory 超类以及每种感兴趣语言的具体工厂，例如 EnglishLanguageFactory 和 FrenchLanguageFactory。当用户为文档指定语言时，程序会实例化相应的语言工厂并将其附加到文档。此后，程序不需要知道文档支持哪种语言。当它需要特定于语言的功能时，可以直接询问 LanguageFactory。例如，当它需要拼写检查器时，可以在工厂上调用 createSpellchecker() 方法，该方法将返回相应语言的拼写检查器。

## 代理模式

代理模式是几种将类的抽象与其底层表示分离的模式之一。代理对象充当真实对象的代用品。当使用真实对象会耗时或不可能时，通常会使用此类对象。例如，考虑一个文档编辑器。文档可能包含多个大对象，例如图片。在打开文档时不加载所有这些图片，文档编辑器可以用图片代理替换所有图片。这些代理不会立即加载图片。只有当用户在文档中向下滚动并到达图片时，文档编辑器才会要求图片代理绘制自身。然后，代理会将工作委托给真实的图片类，后者将加载图片。

## 示例：隐藏网络连接问题

考虑一个联机游戏，其中 Player 类表示已加入游戏的互联网用户。Player 类将包含需要网络连接的功能，例如即时消息功能。如果玩家的连接变慢或无响应，代表该人的 Player 对象将不再能够接收即时消息。

