

lookup 也必须进行修改，以便与现在构成碰撞映射第一个组件的 pair<string, string> 对象一起工作。

```
namespace { // I explain this below – trust me
    HitFunctionPtr lookup(const string& class1,
                          const string& class2)
    {
        static auto_ptr<HitMap>
        collisionMap(initializeCollisionMap());
        // see below for a description of make_pair
        HitMap::iterator mapEntry=
        collisionMap->find(make_pair(class1, class2));
        if (mapEntry == collisionMap->end()) return 0;
        return (*mapEntry).second;
    } // end namespace
}
```

这与我们之前拥有的几乎完全一样。唯一的真正区别是在这条语句中使用了 make_pair 函数：

```
HitMap::iterator mapEntry=
collisionMap->find(make_pair(class1, class2));
```

make_pair 只是标准库中的一个便捷函数（模板）（参见第 35 条），它省去了我们在构造 pair 对象时指定类型的麻烦。我们本可以同样地这样写这条语句：

```
HitMap::iterator mapEntry=
collisionMap->find(pair<string,string>(class1, class2));
```

然而，这需要更多的输入，并且为 pair 指定类型是多余的（它们与 class1 和 class2 的类型相同），因此 make_pair 形式更常用。

因为 makeStringPair、initializeCollisionMap 和 lookup 是在未命名命名空间中声明的，所以每个都必须在同一命名空间内实现。这就是为什么上面的函数实现位于未命名命名空间中（与它们的声明在同一翻译单元内）：这样链接器才能正确地将它们的定义（即实现）与之前的声明关联起来。

我们终于实现了目标。如果向我们的层次结构中添加新的 GameObject 子类，现有类无需重新编译（除非它们希望使用新类）。我们无需维护一团基于 RTTI 的 switch 或 if-then-else 条件语句。向层次结构中添加新类只需要对我们的系统进行明确且局部的更改：在 `initializeCollisionMap` 中添加一个或多个映射插入，以及在与 `processCollision` 实现关联的未命名命名空间中声明新的碰撞处理函数。走到这一步可能花费了大量工作，但至少这趟旅程是值得的。是吗？是吗？

也许。

## 继承与模拟虚函数表

我们必须面对一个最后的问题。（如果此时你在想是否*总会*有一个最后的问题需要面对，那么你确实已经体会到为虚函数设计实现机制的困难了。）只要在调用碰撞处理函数时永远不需要允许基于继承的类型转换，我们所做的一切都能正常工作。但假设我们正在开发一款游戏，有时需要区分商业飞船和军用飞船。我们可以按照如下方式修改我们的层次结构，我们遵循了第 33 条的指导，使具体类 `CommercialShip` 和 `MilitaryShip` 继承自新的抽象类 `SpaceShip`：

![](img/cf6caacae3d358edd9446ba5c4af14fa_264_0.png)

假设商业飞船和军用飞船与某物碰撞时的行为完全相同。那么我们期望能够使用在添加 `CommercialShip` 和 `MilitaryShip` 之前拥有的相同碰撞处理函数。特别是，如果一个 `MilitaryShip` 对象和一个 `Asteroid` 发生碰撞，我们期望

```
void shipAsteroid(GameObject& spaceShip,
                 GameObject& asteroid);
```

被调用。情况并非如此。相反，将抛出一个 `UnknownCollision` 异常。这是因为 `lookup` 将被要求查找与类型名称 "MilitaryShip" 和 "Asteroid" 对应的函数，而在 `collisionMap` 中找不到这样的函数。尽管 MilitaryShip 可以被当作 SpaceShip 来处理，但 lookup 无法得知这一点。

此外，没有简单的方法告诉它。如果你需要实现双重分派，并且需要支持诸如此类的基于继承的参数转换，你唯一实际的办法就是回退到我们之前研究过的双虚函数调用机制。这意味着当你向继承层次结构添加内容时，每个人都必须重新编译，但生活有时就是这样。

## 初始化模拟虚函数表（再述）

关于双重分派，要说的其实就这些，但以如此令人沮丧的基调结束讨论会很不愉快，而不愉快，嗯，就是不愉快。相反，让我们通过概述初始化 collisionMap 的一种替代方法来结束。

目前，我们的设计完全是静态的。一旦我们为两种对象类型之间的碰撞注册了一个函数，那就结束了；我们将永远使用该函数。如果我们希望在游戏进行过程中添加、删除或更改碰撞处理函数，该怎么办？无法做到。

但可以做到。我们可以将存储碰撞处理函数的映射概念转化为一个类，该类提供成员函数，允许我们动态修改映射的内容。例如：

```
class CollisionMap {
public:
typedef void (*HitFunctionPtr) (GameObject&, GameObject&);
void addEntry(const string& type1,
const string& type2,
HitFunctionPtr collisionFunction,
bool symmetric = true); // see below
void removeEntry(const string& type1,
const string& type2);
HitFunctionPtr lookup(const string& type1,
const string& type2);
// this function returns a reference to the one and only
// map -- see Item 26
static CollisionMap& theCollisionMap();
private:
// these functions are private to prevent the creation
// of multiple maps -- see Item 26
CollisionMap();
CollisionMap(const CollisionMap&);
};
```

这个类让我们可以向映射中添加条目、从中删除条目，并查找与特定类型名称对相关联的碰撞处理函数。它还使用第 26 条的技术将 CollisionMap 对象的数量限制为一个，因为我们的系统中只有一个映射。（可以轻松想象拥有多个映射的更复杂的游戏。）最后，它允许我们简化向映射中添加对称碰撞（即类型 T1 的对象撞击类型 T2 的对象的效果与类型 T2 的对象撞击类型 T1 的对象的效果相同的碰撞），方法是在调用 addEntry 且可选参数 symmetric 设置为 true 时自动添加隐含的映射条目。

使用 CollisionMap 类，每个希望向映射中添加条目的客户端都可以直接这样做：

```
void shipAsteroid(GameObject& spaceShip,
                      GameObject& asteroid);
CollisionMap::theCollisionMap().addEntry("SpaceShip",
                                           "Asteroid",
                                           &shipAsteroid);

void shipStation(GameObject& spaceShip,
                 GameObject& spaceStation);
CollisionMap::theCollisionMap().addEntry("SpaceShip",
                                           "SpaceStation",
                                           &shipStation);

void asteroidStation(GameObject& asteroid,
                     GameObject& spaceStation);
CollisionMap::theCollisionMap().addEntry("Asteroid",
                                           "SpaceStation",
                                           &asteroidStation);

...
```

必须小心，确保这些映射条目在任何会调用相关函数的碰撞发生之前被添加到映射中。一种方法是在 GameObject 子类的构造函数中检查，确保每次创建对象时都已添加适当的映射。这种方法在运行时会带来微小的性能损失。另一种方法是创建一个 RegisterCollisionFunction 类：

```
class RegisterCollisionFunction {
public:
  RegisterCollisionFunction(
      const string& type1,
      const string& type2,
      CollisionMap::HitFunctionPtr collisionFunction,
      bool symmetric = true)
  {
    CollisionMap::theCollisionMap().addEntry(type1, type2,
                                             collisionFunction,
                                             symmetric);
  }
};

