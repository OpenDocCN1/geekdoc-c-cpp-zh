

编写一个 C++ **Stock** 类，将数据项指定为私有数据成员。另外，提供默认构造函数、重载构造函数和拷贝构造函数，以及默认构造函数。**Stock** 类还需要提供方法来更新和检索与每个数据成员关联的数据值。另外，提供 + 和 == 运算符的运算符重载。还需要 operator = 重载，它将执行字符串的深拷贝。

使用 **Stock** 类的程序将提供一个菜单，允许用户输入新的 **Stock** 对象、删除现有对象、检索或更新对象的数据值、比较两个 **Stock** 对象的简要描述，并报告当前活动 **Stock** 对象的列表。

- 4. 将问题 3 重写为使用链表而非数组。链表将允许程序处理超过五十个 **Stock** 项目。

- 5. 使用预定义库类 **string** 的对象，一个 C++ 程序应允许用户输入两个独立的 C++ 字符串，将它们存储到 string 对象中，并显示 string 对象的内容。然后，程序应将两个 string 对象的内容连接为一个字符串，并向用户显示连接后的 string 对象。另外，程序应显示所有三个 string 对象的长度。最后，程序应允许用户输入第三个 C++ 字符串，并测试该字符串作为子字符串在连接后的 string 对象中是否存在。程序应向用户显示子字符串在连接后的 string 对象中的起始位置。程序应允许用户输入并测试任意数量的子字符串。使用标准 **string** 库的功能来满足程序的字符串操作要求。

## 继承与委托（多态）

本章讨论了 C++ 中继承的两个方面。首先是继承的基本格式和用法，这通过基类（Base class）和子类（Subclass，也称为依赖类 Dependent class）之间的关系来演示。第二个方面是 C++ 语境中称为多态（Polymorphism）的特性，在应用程序设计与开发领域更常被称为委托（Delegation）。该特性是 C++ 中接口类（Interface class）概念的基础。继承还有许多其他可以开发的方面，并且在更高级的教材中有所介绍。然而，我认为这两个方面对初学者来说最为重要。

### 18.1 继承基础

在之前的类定义中，类的所有对象都共享公共属性——数据成员和方法。然而，在某些情况下，类的一些对象比类的其余对象具有更多属性。在这种情况下，我们将类拆分为两部分。拆分的第一部分或基础部分定义了类中所有对象共享的所有属性。这部分称为基类（Base class）。第二部分或依赖部分定义了仅由类对象子集共享的附加属性。这部分称为依赖类（Dependent class）或子类（Subclass）。通常，一个基类会托管多个依赖类。这种拆分使我们能够指示基类的所有对象共享公共属性，包括一个或多个依赖类的对象。依赖类被认为是基类属性的继承者。

作为继承的示例，我们考虑通常称为银器或平底餐具（flatware）的日常餐具，即刀、叉和勺。基类被指定为 Flatware，所有平底餐具都共享诸如长度和制造材料（如银、钢、塑料或木材）等属性。子类的所有对象首先都是基类的对象。因此，它们都具有长度和材料属性。然而，每个子类都具有一个或多个属性，这些属性在其对象之间共享，但不在其他子类的对象或基类的其他对象之间共享。例如，Knife 子类的对象都具有各种类型的刀刃——直刃、弯刃、空心刃、锯齿刃等。Spoon 子类的对象具有尺寸或容量，即茶匙或汤匙。Fork 子类的对象具有齿数——通常为三或四——用于夹取食物。图 18-1 显示了 Flatware 基类与 Knife、Fork 和 Spoon 依赖类之间的关系，包括它们各种数据成员属性的列表。（完整的类图还将包括方法命名。）

每个依赖类都表示一种由特定属性标识的 Flatware 类型，如图所示，该属性不被任何其他类型的平底餐具共享。然而，所有三种类型的平底餐具都共享上述基类中针对所有平底餐具识别的两个属性，即长度和材料。

我们观察到，Flatware 类子类之间描述的这些关系是持久的关系。即，勺子永远是勺子，刀子永远是刀子，叉子永远是叉子，而这三者永远都是平底餐具对象。这是我们对这些类型平底餐具在日常世界以及我们为其编写的任何程序应用程序生命周期中的认知。这与基于组合（composition）发展起来的关系不同，后者是暂时的，并且可能在应用程序运行过程中更新。

### 图 18.1

- 类继承
- Flatware 类
- Knife 类
- Fork 类
- Spoon 类
- 依赖类

### 18.1.1 支持继承的类语法

支持继承的关键语法项是类定义中依赖类名称后面的单个冒号 (:)。单个冒号和关键字 public 用于定义 **Dependent** 类对 **Base** 类的依赖。此外，**protected** 限定符位于 **Base** 类的数据成员之上，以指定 **Dependent** 类的对象可以立即访问其 **Base** 类的数据成员。然而，其他程序代码无法立即访问这些数据成员。下面展示了 **Flatware** 类及其三个依赖类的定义中此语法的用法，包括其方法的原型定义。

```
class Flatware {
protected: // Base class data members are designated as protected
    double length;
    char* material;
public:
    Flatware () // Default Constructor
    { length = 0;
      material = new char [1];
      *material = '\0'; }
    ~Flatware () // Destructor
    { delete [] material; }
    void updateLength (double);
    double retrieveLength ();
    bool updateMaterial (char*);
    char* retrieveMaterial ();
};
```

```
class Knife : public Flatware // Designate public access to Base class data
// members and methods
{
private: // Dependent class data members designated as private
    char* bladeType;
public:
    Knife ()
    { bladeType = new char [1];
      *bladeType = '\0'; }
    ~Knife () // Destructor
    { delete [] bladeType; }
    void updateBladeType (char*);
    char* retrieveBladeType ();
};
```

```
class Fork : public Flatware {
private:
int numberTines;
public:
Fork( ) { numberTines = 4; } // typical number
void updateNumberTines(int);
int retrieveNumberTines( );
};
```

```
class Spoon : public Flatware {
private:
double capacity; // in multiples of teaspoons
public:
Spoon( ) { capacity = 1; } // i.e. one teaspoon
void updateCapacity(double);
double retrieveCapacity( );
};
```

在这些类定义中，还有其他四个语法项需要我们注意。第一是依赖类中数据成员的访问模式为 private。关键字 private 假设依赖类处于依赖的顶层，其数据成员对任何其他程序代码都不可立即访问，并且必须通过这些类的方法来访问。

第二个语法项是每个依赖类中的访问限定符 public。也可以提供访问限定符 private 或 protected。然而，通常情况下，此位置的关键字 private 或 protected 要求通过基类的公共方法来访问基类的数据成员。因此，由于这种访问限制，它们不常被使用，该限制要求依赖类的方法使用基类的方法来访问基类的数据成员。通常，依赖类的方法被编写为直接访问其基类的数据成员。

