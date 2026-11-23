

![](img/824a9160aaa61f71870f6e44ff1591b0_1023_0.png)

![](img/824a9160aaa61f71870f6e44ff1591b0_1023_1.png)

现在，假设程序中有一个 `CarFactory` 对象。当程序中的代码（例如汽车经销商）想要一辆新车时，它会在 `CarFactory` 对象上调用 `requestCar()`。根据该汽车工厂到底是 `ToyotaFactory` 还是 `FordFactory`，代码会得到一辆 `Toyota` 或一辆 `Ford`。图 29-4 显示了使用 `ToyotaFactory` 的汽车经销商程序中的对象。

![](img/824a9160aaa61f71870f6e44ff1591b0_1023_2.png)

图 29-5 显示了同一个程序，但使用 `FordFactory` 代替了 `ToyotaFactory`。请注意，`CarDealer` 对象及其与工厂的关系保持不变。

![](img/824a9160aaa61f71870f6e44ff1591b0_1023_3.png)

本示例演示了如何将多态性与工厂结合使用。当你向汽车工厂请求一辆车时，你可能不知道它是丰田工厂还是福特工厂，但无论哪种情况，它都会给你一辆可以驾驶的 `Car`。这种方法可以构建易于扩展的程序；只需更改工厂实例，即可让程序使用完全不同的一组对象和类。

## 工厂的实现

使用工厂的一个原因是，你想要创建的对象的类型可能取决于某些条件。例如，如果你想要一辆车，你可能希望将订单下到迄今为止收到请求最少的工厂，而不管你最终得到的车是丰田还是福特。下面的实现展示了如何在 C++ 中编写此类工厂。

首先需要的是汽车的类层次结构。为了使本示例简洁，Car 类只有一个返回汽车描述的抽象方法：

```cpp
class Car
{
public:
    virtual ~Car() = default; // Always a virtual destructor!
    virtual std::string_view info() const = 0;
};

class Ford : public Car
{
public:
    virtual std::string_view info() const override { return "Ford"; }
};

class Toyota : public Car
{
public:
    virtual std::string_view info() const override { return "Toyota"; }
};
```

CarFactory 基类稍微有趣一些。每个工厂都会跟踪生产的汽车数量。当公共 requestCar() 方法被调用时，工厂生产的汽车数量加一，并调用纯虚函数 createCar() 来创建并返回一辆新车。其思想是，各个工厂重写 createCar() 以返回相应类型的汽车。CarFactory 本身实现了 requestCar()，负责更新生产的汽车数量。CarFactory 还提供一个公共方法来查询每个工厂生产的汽车数量。

CarFactory 类及其派生类的类定义如下：

```cpp
#include "Car.h"
#include <cstddef>
#include <memory>

class CarFactory
{
public:
    virtual ~CarFactory() = default; // Always a virtual destructor!
    std::unique_ptr<Car> requestCar();
    size_t getNumberOfCarsProduced() const;

protected:
    virtual std::unique_ptr<Car> createCar() = 0;

private:
    size_t mNumberOfCarsProduced = 0;
};
```

```cpp
class FordFactory : public CarFactory
{
protected:
    virtual std::unique_ptr<Car> createCar() override;
};
```

```cpp
class ToyotaFactory : public CarFactory
{
protected:
    virtual std::unique_ptr<Car> createCar() override;
};
```

如你所见，派生类只需重写 `createCar()` 以返回其生产的特定类型的汽车。`CarFactory` 层次结构的实现如下：

```cpp
// Increment the number of cars produced and return the new car.
std::unique_ptr<Car> CarFactory::requestCar()
{
    ++mNumberOfCarsProduced;
    return createCar();
}

size_t CarFactory::getNumberOfCarsProduced() const
{
    return mNumberOfCarsProduced;
}

std::unique_ptr<Car> FordFactory::createCar()
{
    return std::make_unique<Ford>();
}

std::unique_ptr<Car> ToyotaFactory::createCar()
{
    return std::make_unique<Toyota>();
}
```

本示例中使用的实现方法称为*抽象工厂*，因为创建的对象类型取决于正在使用的工厂类的哪个*具体*派生类。类似的模式可以在单个类中实现，而不是类层次结构。在这种情况下，单个 `create()` 方法可以接受一个类型或字符串参数，并根据该参数决定创建哪个对象。例如，`CarFactory` 类可以提供一个 `requestCar()` 方法，该方法接受一个表示要构建的汽车类型的字符串，并构建相应的汽车。

> **注意** 工厂方法是实现虚拟构造函数的一种方式，虚拟构造函数是创建不同类型对象的方法。例如，`requestCar()` 方法会创建丰田汽车或福特汽车，具体取决于它被调用的具体工厂对象。

## 使用工厂

使用工厂的最简单方法是实例化它并调用相应的方法，如下面的代码片段所示：

```cpp
ToyotaFactory myFactory;
auto myCar = myFactory.requestCar();
cout << myCar->info() << endl; // Outputs Toyota
```

一个更有趣的示例利用虚拟构造函数的想法，在生产汽车数量最少的工厂中构建一辆车。为此，你可以创建一个名为 LeastBusyFactory 的新工厂，它从 CarFactory 派生，并在其构造函数中接受多个其他 CarFactory 对象。与所有 CarFactory 类一样，LeastBusyFactory 重写了 createCar() 方法。其实现会在传递给构造函数的工厂列表中找到最不繁忙的工厂，并请求该工厂创建一辆车。下面是此类工厂的实现：

```cpp
class LeastBusyFactory : public CarFactory
{
public:
    // Constructs a LeastBusyFactory instance, taking ownership of
    // the given factories.
    explicit LeastBusyFactory(vector<unique_ptr<CarFactory>>&& factories);

protected:
    virtual unique_ptr<Car> createCar() override;

private:
    vector<unique_ptr<CarFactory>> mFactories;
};

LeastBusyFactory::LeastBusyFactory(vector<unique_ptr<CarFactory>>&& factories)
    : mFactories(std::move(factories))
{
    if (mFactories.empty())
        throw runtime_error("No factories provided.");
}

unique_ptr<Car> LeastBusyFactory::createCar()
{
    CarFactory* bestSoFar = mFactories[0].get();
    for (auto& factory : mFactories) {
        if (factory->getNumberOfCarsProduced() <
            bestSoFar->getNumberOfCarsProduced()) {
            bestSoFar = factory.get();
        }
    }
    return bestSoFar->requestCar();
}
```

下面的代码使用此工厂，从生产汽车数量最少的工厂构建十辆汽车，不管它们是什么品牌。

```cpp
vector<unique_ptr<CarFactory>> factories;

// Create 3 Ford factories and 1 Toyota factory.
factories.push_back(make_unique<FordFactory>());
factories.push_back(make_unique<FordFactory>());
factories.push_back(make_unique<FordFactory>());
factories.push_back(make_unique<ToyotaFactory>());

// To get more interesting results, preorder some cars.
factories[0]->requestCar();
factories[0]->requestCar();
factories[1]->requestCar();
factories[3]->requestCar();

// Create a factory that automatically selects the least busy
// factory from a list of given factories.
LeastBusyFactory leastBusyFactory(std::move(factories));

// Build 10 cars from the least busy factory.
for (size_t i = 0; i < 10; i++) {
    auto theCar = leastBusyFactory.requestCar();
    cout << theCar->info() << endl;
}
```

执行时，程序会打印出每辆生产的汽车的品牌：

- Ford
- Ford
- Ford
- Toyota
- Ford
- Ford
- Ford
- Toyota
- Toyota
- Ford

结果相当可预测，因为循环实际上以轮询方式遍历工厂。但是，可以想象一个场景，即多个经销商正在请求汽车，而每个工厂的当前状态并不那么可预测。

## 工厂的其他用途

你还可以将工厂模式用于模拟现实世界工厂之外的场景。例如，考虑一个文字处理器，你希望支持不同语言的文档，每个文档使用一种语言。文字处理器中有许多方面，文档语言的选择都需要不同的支持：文档中使用的字符集（是否需要带重音符号的字符）、拼写检查器、同义词词典以及文档的显示方式，仅举几例。你可以使用工厂来设计一个简洁的文字处理器，方法是编写一个抽象 LanguageFactory 基类和每种感兴趣语言的具体工厂，例如 EnglishLanguageFactory 和 FrenchLanguageFactory。当用户为文档指定一种语言时，程序会实例化相应的语言工厂并将其附加到文档。此后，程序不需要知道是哪种语言

