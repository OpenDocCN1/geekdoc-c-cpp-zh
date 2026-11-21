

再次考虑 A-B-C-D 继承层次结构以及 Item 24 中描述的 D 对象的可能对象布局：

![](img/cf6caacae3d358edd9446ba5c4af14fa_258_0.png)

| 成员 |
| --- |
| B 数据成员 |
| vptr |
| 指向虚基类的指针 |
| C 数据成员 |
| vptr |
| 指向虚基类的指针 |
| D 数据成员 |
| A 数据成员 |
| vptr |

D 对象中的四个类部分各自拥有不同的地址。这一点很重要（因为尽管指针和引用的行为不同（参见 Item 1），但编译器通常在生成的代码中使用指针来实现引用。因此，按引用传递通常通过传递对象指针来实现。当带有多个基类的对象（例如 D 对象）按引用传递时，编译器传递正确地址至关重要——即被调用函数中参数的声明类型所对应的地址。

但是，如果你欺骗了编译器，告诉它你的函数期望一个 GameObject，而实际上它期望的是 SpaceShip 或 SpaceStation 呢？那么在调用函数时，它们会传递错误的地址，导致的运行时后果可能非常严重。此外，要确定问题的原因也会非常困难。不鼓励强制类型转换有充分的理由。这就是其中之一。

好吧，所以强制类型转换行不通。没问题。但是 HitMap 愿意包含的函数指针与 hitSpaceShip、hitSpaceStation 和 hitAsteroid 函数的指针之间的类型不匹配仍然存在。解决冲突只有一种方法：更改函数的类型，使它们都接受 GameObject 参数：

```cpp
class GameObject {
public:
    // this is unchanged
    virtual void collide(GameObject& otherObject) = 0;
    ...
};
```

```cpp
class SpaceShip: public GameObject {
public:
virtual void collide(GameObject& otherObject);
// these functions now all take a GameObject parameter
virtual void hitSpaceShip(GameObject& spaceShip);
virtual void hitSpaceStation(GameObject& spaceStation);
virtual void hitAsteroid(GameObject& asteroid);
};
```

我们基于虚函数解决双分派问题的方案重载了函数名 collide。现在我们可以理解为什么在这里没有效仿——为什么我们决定改用成员函数指针的关联数组。所有 hit 函数都接受相同的参数类型，因此我们必须给它们起不同的名字。

现在我们可以按我们一直想要的方式编写 initializeCollisionMap 了：

```cpp
HitMap * SpaceShip::initializeCollisionMap()
{
HitMap *pm = new HitMap;
(*pm)["SpaceShip"] = &hitSpaceShip;
(*pm)["SpaceStation"] = &hitSpaceStation;
(*pm)["Asteroid"] = &hitAsteroid;
return pm;
}
```

遗憾的是，我们的 hit 函数现在得到的是一个通用的 GameObject 参数，而不是它们期望的派生类参数。为了使现实符合预期，我们必须在每个函数的开头使用 dynamic_cast（参见 Item 2）：

```cpp
void SpaceShip::hitSpaceShip(GameObject& spaceShip)
{
SpaceShip& otherShip=
dynamic_cast<SpaceShip&>(spaceShip);
process a SpaceShip-SpaceShip collision;
}
```

```cpp
void SpaceShip::hitSpaceStation(GameObject& spaceStation)
{
SpaceStation& station=
dynamic_cast<SpaceStation&>(spaceStation);
process a SpaceShip-SpaceStation collision;
}
```

```cpp
void SpaceShip::hitAsteroid(GameObject& asteroid)
{
    Asteroid& theAsteroid =
        dynamic_cast<Asteroid&>(asteroid);
    process a SpaceShip-Asteroid collision;
}
```

如果转换失败，每个 dynamic_cast 都会抛出 bad_cast 异常。当然，它们永远不应该失败，因为 hit 函数绝不应该以错误的参数类型被调用。不过，谨慎总比后悔好。

## 使用非成员碰撞处理函数

我们现在知道如何构建一个类似 vtbl 的关联数组，以实现双分派的下半部分，并且我们知道如何将关联数组的细节封装在查找函数中。然而，由于该数组包含成员函数指针，如果游戏中添加了新的 GameObject 类型，我们仍然需要修改类定义，这意味着每个人都必须重新编译，即使是那些不关心新对象类型的人也是如此。例如，如果将 Satellite 添加到我们的游戏中，我们就必须在 SpaceShip 类中添加一个处理卫星与飞船之间碰撞的函数声明。然后所有 SpaceShip 客户端都必须重新编译，即使他们对卫星的存在毫不在意。这就是导致我们拒绝基于纯虚函数的双分派实现的问题，而那个方案比我们刚才看到的方案要少得多工作。

如果我们的关联数组包含非成员函数指针，重新编译的问题就会消失。此外，转向非成员碰撞处理函数将使我们能够解决迄今忽略的一个设计问题，即不同类型对象之间的碰撞应该在哪个类中处理？使用我们刚刚开发的实现，如果对象 1 和对象 2 发生碰撞，且对象 1 碰巧是 processCollision 的左侧参数，则碰撞将在对象 1 的类中处理。然而，如果对象 2 碰巧是 processCollision 的左侧参数，则碰撞将在对象 2 的类中处理。这合理吗？将类型 A 和类型 B 对象之间的碰撞由 A 和 B 以外的某个中立位置（即两个类之外）来处理，岂不更好吗？

如果我们将碰撞处理函数移出类，就可以向客户端提供包含类定义但不含任何 hit 或 collide 函数的头文件。然后我们可以按照如下方式组织 processCollision 的实现文件：

```cpp
#include "SpaceShip.h"
#include "SpaceStation.h"
#include "Asteroid.h"
namespace {
    // unnamed namespace - see below
    // primary collision-processing functions
    void shipAsteroid(GameObject& spaceShip,
                      GameObject& asteroid);
    void shipStation(GameObject& spaceShip,
                     GameObject& spaceStation);
    void asteroidStation(GameObject& asteroid,
                         GameObject& spaceStation);
    ...
    // secondary collision-processing functions that just
    // implement symmetry: swap the parameters and call a
    // primary function
    void asteroidShip(GameObject& asteroid,
                      GameObject& spaceShip)
    { shipAsteroid(spaceShip, asteroid); }
    void stationShip(GameObject& spaceStation,
                     GameObject& spaceShip)
    { shipStation(spaceShip, spaceStation); }
    void stationAsteroid(GameObject& spaceStation,
                         GameObject& asteroid)
    { asteroidStation(asteroid, spaceStation); }
    ...
    // see below for a description of these types/functions
    typedef void (*HitFunctionPtr) (GameObject&, GameObject&);
    typedef map< pair<string,string>, HitFunctionPtr > HitMap;
    pair<string,string> makeStringPair(const char *s1,
                                       const char *s2);
    HitMap * initializeCollisionMap();
    HitFunctionPtr lookup(const string &class1,
                          const string &class2);
} // end namespace
void processCollision(GameObject& object1,
                      GameObject& object2)
{
    HitFunctionPtr phf = lookup(typeid(object1).name(),
                                typeid(object2).name());
    if (phf) phf(object1, object2);
    else throw UnknownCollision(object1, object2);
}
```

请注意使用未命名命名空间来包含用于实现 processCollision 的函数。此类未命名命名空间中的所有内容对当前翻译单元（基本上是当前文件）是私有的——这就像在文件作用域将函数声明为 static 一样。然而，随着命名空间的出现，文件作用域的 static 已被弃用，因此一旦编译器支持，你应该尽早习惯使用未命名命名空间。

从概念上讲，此实现与使用成员函数的实现相同，但有一些细微差别。首先，HitFunctionPtr 现在是非成员函数指针的 typedef。其次，异常类 CollisionWithUnknownObject 已重命名为 UnknownCollision，并修改为接受两个对象而不是一个。最后，lookup 现在必须接受两个类型名称并执行双分派的两个部分。这意味着我们的碰撞映射现在必须保存三个信息：两个类型名称和一个 HitFunctionPtr。

出人意料的是，标准 map 类被定义为仅保存两个信息。我们可以通过使用标准 pair 模板来巧妙解决这个问题，它允许将两个类型名称捆绑为一个对象。initializeCollisionMap 及其 makeStringPair 辅助函数如下所示：

```cpp
// we use this function to create pair<string,string>
// objects from two char* literals. It's used in
// initializeCollisionMap below. Note how this function
// enables the return value optimization (see Item 20).
namespace { // unnamed namespace again - see below
pair<string,string> makeStringPair(const char *s1,
                                   const char *s2)
{
    return pair<string,string>(s1, s2); // char *
} // end namespace

namespace { // still the unnamed namespace - see below
HitMap * initializeCollisionMap()
{
    HitMap *phm = new HitMap;

    (*phm)[makeStringPair("SpaceShip","Asteroid")] =
        &shipAsteroid;

    (*phm)[makeStringPair("SpaceShip", "SpaceStation")] =
        &shipStation;

    ...

    return phm;
} // end namespace
```

