

扩展中的静态变量。它们仅供内部使用，不应出现在公共头文件中。

### 注意

扩展（将在第 11 章“Categories, Extensions, and Security”中介绍）将方法声明移至实现文件。它们提供了一种方法，将仅供内部使用的方法声明从公共视图中隐藏起来。扩展接口部分以 @interface 开头，同一行后跟被扩展的类名和一组空括号。它以通常的方式以 @end 结尾。在扩展中声明的方法以通常的方式在类的 @implementation 部分中实现。

### 清单 7.3 CouponDispenserFixed/Coupon.m

```objective-c
#import "Coupon.h"

#define INITIAL_COUPON_ALLOCATION 100

// The static keyword here just limits the scope of availableCoupons
// to this file
static int availableCoupons = INITIAL_COUPON_ALLOCATION;

// Declare private accessors in an extension

@interface Coupon ()

+ (int) availableCoupons;
+ (void) setAvailableCoupons:(int) inAvailableCoupons;

@end

@implementation Coupon

+ (int) availableCoupons
{
    return availableCoupons;
}

+ (void) setAvailableCoupons:(int) inAvailableCoupons
{
    availableCoupons = inAvailableCoupons;
}

- (id) init
{
    if (self = [super init] )
    {
        if ( [[self class] availableCoupons] == 0 )
        {
            [self release];
            return nil;
        }
        [[self class] setAvailableCoupons:
            [[self class] availableCoupons]-1 ];
    }
    return self;
}

+ (int) numberCouponsLeft
{
    return [self availableCoupons];
}

+ (void) resetCoupon
{
    [self setAvailableCoupons: INITIAL_COUPON_ALLOCATION];
}

@end
```

清单 7.4 和 7.5 展示了 NewCoupon 子类。为 NewCoupon 提供其自己的静态变量 availableNewCoupons，并重写私有访问器方法 availableCoupons 和 setAvailableCoupons: 以引用 availableNewCoupons，这使得 Coupon 和 NewCoupon 可以拥有最大优惠券数量的独立值。

### 清单 7.4 NewCoupon.h

```objective-c
#import <Foundation/Foundation.h>
#import "Coupon.h"

@interface NewCoupon : Coupon
{
}

@end
```

### 清单 7.5 NewCoupon.m

```objective-c
#import "NewCoupon.h"

#define INITIAL_NEW_COUPON_ALLOCATION 50

static int availableNewCoupons = INITIAL_NEW_COUPON_ALLOCATION;

@interface NewCoupon ()

+ (int) availableCoupons;
+ (void) setAvailableCoupons:(int) inAvailableCoupons;

@end

@implementation NewCoupon

+ (int) availableCoupons
{
    return availableNewCoupons;
}

+ (void) setAvailableCoupons:(int) inAvailableCoupons
{
    availableNewCoupons = inAvailableCoupons;
}

// This method overrides the superclass implementation so each
// class can have its own value for the initial allocation.

+ (void) resetCoupon
{
    [self setAvailableCoupons: INITIAL_NEW_COUPON_ALLOCATION];
    ...
}

@end
```

在清单 7.3 和 7.5 中，Coupon 和 NewCoupon 分别拥有独立的静态变量 availableCoupons 和 availableNewCoupons。每个类还拥有类访问器方法 availableCoupons 和 setAvailableCoupons: 的自身实现，以访问类的静态变量。

在清单 7.3 中，init 通过调用类访问器方法 availableCoupons 和 setAvailableCoupons: 来获取和设置剩余优惠券的数量，而不是直接访问静态变量。结构：

[[self class] availableCoupons]

确保为以下两者调用正确的 availableCoupons 版本：

[[Coupon alloc] init]

和：

[[NewCoupon] alloc init]

## 摘要

- 类方法由以 + 而非 - 开头的声明指示。
- 调用类方法时，使用类名或指向类对象的指针作为消息接收者。
- 指向类对象的指针可以存储在类型为 Class 的变量中。
- 类对象没有实例变量，并且不能使用类实例的实例变量或方法。
- 最常见的类方法是 alloc，它是一个工厂方法，用于创建类的实例。
- 类方法的第二常见用途是便利构造函数。便利构造函数返回已初始化的类实例。
- 类变量的功能可以使用静态变量来复制，但子类化使用外部变量的类需要额外的工作。

## 练习

- 1. 创建一个类 Train，以及你原始类的一个子类 BulletTrain。（出于本练习的目的，这些类不需要执行任何操作。）
  - 为 Train 编写一个便利构造函数，BulletTrain 将继承该构造函数。
  - 编写一个小程序，分别使用便利构造函数获取 Train 的实例和 BulletTrain 的实例。
  - 记录返回的实例，以证明你的便利构造函数工作正常。

- 2. 假设你有一个抽象类 Dog，其子类有 AmericanDog、JapaneseDog 和 ItalianDog。要求你编写一小段代码来记录 Dog 的吠叫声。以下代码有什么问题（这是一个设计问题，而非语法问题）：

```objective-c
Dog *myDog = ...

if ( [myDog isMemberOfClass: [AmericanDog class]] )
{
    NSLog(@"woof woof");
}
else if ( [myDog isMemberOfClass: [JapaneseDog class]] )
{
    NSLog(@"wan wan");
}
else if ( [myDog isMemberOfClass: [ItalianDog class]] )
{
    NSLog(@"bau bau");
}
```

你会如何改进设计？如果添加 FrenchDog 子类，代码（旧版和新版）需要如何修改？

- 3. 编写一个使用 Coupon 类第一个版本的程序（请参阅清单 7.1 和 7.2）：
  - 创建子类 NewCoupon 的一个 naive 版本（不包含清单 7.3、7.4 和 7.5 中所示的改进）。
  - 在你的程序中，获取一个 Coupon 实例，然后记录剩余 Coupons 和 NewCoupons 的数量。
  - 然后获取一个 NewCoupon 实例，再次记录剩余 Coupons 和 NewCoupons 的数量。
  - 验证类 Coupon 和 NewCoupon 正在共享一个剩余优惠券数量。

- 4. 在练习 3 的程序中，将 Coupon 和 NewCoupon 的版本替换为修正后的版本（请参阅清单 7.3、7.4 和 7.5）。验证类 Coupon 和 NewCoupon 现在正在独立跟踪它们的剩余优惠券。

- 5. 采用练习 4 的程序，添加一种新的优惠券类型 NewCoupon2，它是 NewCoupon 的子类。验证 Coupon、NewCoupon 和 NewCoupon2 都有其剩余优惠券的独立版本。

- 6. 采用练习 5 的程序，将保存剩余优惠券数量的静态变量的初始化移至类 initialize 方法中。每个类都需要一个 initialize 方法。（在简单赋值的情况下这样做没有好处，但在实际程序中，你可能会使用 initialize 方法从默认系统或其他磁盘资源读取初始优惠券数量。）

## 框架

假设你有一些不错的木工技能，需要建造一栋房子。你可以带着工具进入森林，砍伐树木、加工木材，并从原材料开始手工制作所需的一切。结果小屋可能是工艺精品，但这几乎不是获得可用住所的高效方式。更高效的做法是去当地的建材店，研究那里精美的预制门、窗和其他组件。Objective-C 中相当于当地建材店的是一组框架。框架是预定义类和有用函数的存储库，你可以在构建应用程序时使用它们。它们是 Java 或 C++ 类库的 Objective-C 等效物。

框架的一个重要属性是它们是动态加载的共享资源。框架包含的可执行代码或资源在系统中只需存在一份。只要可能，只将一份加载到内存中，并由所有需要它的应用程序共享。虽然磁盘空间似乎日益不成问题，但内存仍然非常宝贵。

如果你正在构建 GUI 应用程序，为 UI 使用框架可以保持你的 UI 与其他应用程序 UI 之间的一定一致性。这有助于用户，因为使用其他应用程序获得的经验可以迁移到你的应用程序中。

本章介绍了什么是框架以及如何在程序中使用框架。接着，从高层次描述性地探讨了你在编写 Mac OS X 或 iOS 程序时可能遇到的一些框架。下一章将更详细地探讨 Foundation 框架。Foundation 框架定义了 `NSObject`（Objective-C 对象的根类）、用于字符串、数组、集合、字典和数字对象的类，以及封装与操作系统交互的对象。

### 什么是框架？

框架是一种 *包*——一种具有指定布局的目录层次结构，它将共享动态库、头文件和资源（图像、声音、nib 文件）组合在一个地方。你为 Mac OS X 和 iPhone 需要的共享动态库

