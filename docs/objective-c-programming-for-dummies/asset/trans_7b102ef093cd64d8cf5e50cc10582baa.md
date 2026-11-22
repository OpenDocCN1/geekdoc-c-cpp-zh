
## 使用已声明的属性

你很快就会发现，你会大量使用已声明的属性（大多数人只是称它们为 *属性*）。如果你需要让程序中其他对象可以访问某个实例变量，就需要为该特定实例变量创建访问器方法。

访问器方法实际上是使用 *getter 方法* 获取和使用 *setter 方法* 设置实例变量的值。多年来，程序员不得不自己编写这些方法，或者购买能够替他们完成这项工作的附加工具（通常在程序员频道深夜时段做广告）。负责 Objective-C 的那些好心人在推出带有 *已声明属性* 功能的 Objective-C 2.0 时，来拯救了我们大家。现在，编译器可以根据你在 *属性声明* 中给出的指令，为你编写访问方法。这有点像让班上最聪明的孩子帮你做作业，而你则和朋友们在奶昔店闲逛。

Objective-C 通过在接口文件中使用 `@property` 声明，为你创建 getter 和 setter 方法。与属性关联的 getter 和 setter 方法的默认名称分别是 getter 的 *whateverThePropertyNameIs*（是的，默认 getter 方法名称与属性名称相同）和 setter 的 *setWhateverThePropertyNameIs:*。（你将斜体部分替换为实际的属性名称或标识符。）例如，为 `exchangeRate` 实例变量生成的访问器是 getter 的 `exchangeRate` 和 setter 的 `setExchangeRate:`。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_332_0.png)

## 添加属性

如果你一直跟着我做，我将扩展你在第 12 章中所做的内容。如果你希望从你中断处的项目干净副本开始，可以使用第 14 章文件夹中第 14 章 Start Here 文件夹里的项目。

要为 `Destination` 类声明一些属性，请在 `Destination.h` 中添加粗体代码，并删除 Listing 14-1 中的粗体、斜体、带下划线代码。

## 列表 14-1：向 Destination 类添加属性

```
#import <Foundation/Foundation.h>
@class Budget;
@interface Destination : NSObject {
    NSString* country;
    NSMutableArray *transactions;
    Budget *theBudget;
}
@property (nonatomic, strong) NSString* country;
@property (readwrite) double exchangeRate;
- (id) initWithCountry: (NSString*) theCountry
    andBudget: (double) budgetAmount
    withExchangeRate: (double) theExchangeRate;
- (void) spendCash: (double) aTransaction;
- (void) chargeCreditCard: (double) aTransaction;
- (double) leftToSpend;
@end
```

创建访问器方法是一个简单的过程，通过 @property 声明实现，它告诉编译器为这些变量创建访问器方法。

你刚才就是这么做的——为 country 和 exchangeRate 编写了相应的 @property 声明。这些声明指定了访问器方法的行为方式。我在下一节中会确切解释这意味着什么。

这就是在你的类中使用属性所需做的全部工作。在你的 @interface 文件中声明的每个 @property，Objective-C 在你构建代码时都会为你创建所有访问器方法。

## 实现已声明的属性

归根结底，你在代码中只需做一件事，让编译器创建访问器：在接口文件中将实例变量声明为 @property。

这很简单，但 @property 声明中有几个有趣的部分，因此我在此进行解释。

该声明指定了属性的名称和类型，以及一些属性，这些属性向编译器提供关于你希望如何实现访问器方法的精确信息。

## 强属性和弱属性

当两个对象都包含对彼此的引用时，就会发生一种内存管理挑战。当需要释放这两个对象的内存时，ARC 会遇到困难，因为尝试释放对象 A 的内存会导致它检查是否有其他对象仍持有对它的引用——那将是对象 B。当 ARC 尝试释放对象 B 的内存时，它发现对象 A 仍持有对它的引用。只有当另一个对象被回收时，每个对象才能被回收。因此，ARC 依赖你通过为属性使用 强 和 弱 属性来给它一个提示，说明哪个引用比另一个更重要（默认使用 强）。如果对象 A 持有对对象 B 的强引用，那么只要对象 A 仍在使用，应用程序就不会释放对象 B 的内存。为防止上述挑战，对象 B 应该将其对对象 A 的引用标记为 弱，这样应用程序就知道可以释放对象 A 的内存而不会给对象 B 带来问题。通常，你不需要担心使用这些属性属性，但总有一天你可能需要在对象之间创建互相引用的关系——一个例子是容器对象维护对其包含对象的关系，而包含对象维护指回其容器的引用。容器应将其对包含对象的引用维护为 强；包含对象应将其对容器的引用维护为 弱。

例如，该声明

```
@property (readwrite) double exchangeRate;
```

声明一个名为 exchangeRate 的属性，它是 double 类型。属性 (读写) 告诉编译器，该属性可以在对象外部读取和更新。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_334_0.png)

你也可以指定 只读，在这种情况下，实现中只实现 getter 方法。这意味着，如果你尝试使用访问器赋值（我将在稍后解释如何对可更新的变量执行此操作），你会得到编译器错误。

现在看一下以下声明：

```
@property (nonatomic, strong) NSString* country;
```

它声明一个名为 country 的属性，它是指向 NSString 对象的指针。括号内包含两个属性：nonatomic 和 强。

nonatomic 针对多线程系统的一个重要技术考量，这超出了本书的范围。nonatomic 对于像这样的应用程序来说工作良好。

强 指示编译器，在拥有对象（在此例中为 Destination）被回收之前，不要回收被引用对象的内存。因为分配给 Destination 的 NSString 可能会被其他对象引用，强 防止应用程序在引用自身的某个其他对象被回收时放弃 NSString 所占用的内存。

还有，哦，是的，nonatomic 和 强 仅适用于对象指针。

在第 13 章中，我将介绍自动引用计数（ARC），这是 Objective-C 的一个重要功能，使管理应用程序的内存变得简单而容易。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_335_0.png)

## 从类内部访问实例变量

声明属性后，你可以从其他对象或 main 中访问它们。但在展示那之前，我想向你展示如何在类内部访问它们。

你可以在代码中使用 getter 和 setter 访问器。Objective-C 为你的属性创建的访问器遵循简单的命名模式。例如，对于名为 country 的属性，getter 是

```
NSString* myCountry = [self country];
```

对于同一属性，setter 是

```
[self setCountry:aCountry];
```

你也可以使用点语法（其他面向对象语言的移民会认出）：

```
NSString* aCountry = self.country;
self.country = aCountry;
```

现在，我希望你更新 Destination.m 以使用属性，方法是删除 Listing 14-2 中的粗体、斜体、带下划线代码，并添加粗体代码。

## 列表 14-2：在 Destination 类中使用访问器

```
#import "Destination.h"
#import "CashTransaction.h"
#import "CreditCardTransaction.h"
#import "Budget.h"
```
