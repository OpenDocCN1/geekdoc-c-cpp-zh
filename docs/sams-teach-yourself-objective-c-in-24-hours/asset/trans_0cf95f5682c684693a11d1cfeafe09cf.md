

## 使用 description 进行调试

description 是 NSObject 协议的一部分，因此可以在任何对象上调用。它返回对象的 NSString 描述。这对于调试非常有用。与任何方法一样，如果需要，你可以重写它以提供更多或不同的信息。

你可以调用超类的任何方法，但受到声明方法时设置的一些约束限制。这里有两种模式。第一种是通过调用同名超类方法来向上移动继承结构的非常特定的情况。换句话说，在这个示例中，这意味着编写

```
[super draw];
```

在 MyAbstractView 和 MyView 中。如果你使用这种结构，对 super 的调用几乎总是方法的第一行或最后一行。这意味着你可以在 MyAbstractView 中编写一些设置代码，并在调用 MyView 中 draw 的自定义代码之前先调用它。当你希望在通用代码之前执行自定义代码时，会将对 super 的调用用作方法的最后一行。在绘图的情况下，你通常希望通用绘图例程在绘制数据之前先运行。在保存数据或处置对象等情况下，你通常希望在让对象保存甚至处置自己之前先执行自己的保存操作。

当你调用超类中与自身方法名称不同的方法时，该代码可以位于项目中的任何位置。

在类的实例没有定义方法的情况下，消息会沿类层次结构向上传递，直到找到层次结构中定义该方法的第一个类。在所示的层次结构中，发送给 MySpecificView 实例的 draw 消息会向上传递，因为该方法未在 MySpecificView 中声明。接下来会转到 MyView，它确实实现了该方法，因此将执行该代码。除非 MyView 中的 draw 调用

```
[super draw];
```

否则消息不会继续向上传递链。

在大多数面向对象编程语言中实现抽象类非常常见。这些类不打算被实例化。它们设计用于被子类化，正是这些子类被实例化。抽象类中的方法由子类通过调用 super 来调用。这些方法不一定与子类方法同名。因此，你可能会发现子类方法 draw 调用超类的 prepareForDraw 方法。抽象类让你为自己和其他人提供架构，以便提供详细的具体子类。UIDocument 是抽象类的一个很好示例：如果你使用它，你会重写它。

## 引入协议

抽象类并非 Objective-C 特有，因为你可以在大多数面向对象编程语言中使用它们。但是，Objective-C 还使用另一种与抽象类有些相似的概念，你可能会经常使用。

协议是不属于特定类的方法组。你以与定义类某些相同的方式定义协议，但不是通过实例化类来访问这些方法，而是当类采用协议时访问这些方法。采用协议意味着宣布你的类将实现为协议定义的一些方法。

**提示**
在声明协议时，你可以指定哪些方法是必需的，哪些是可选的。

有关协议的更多信息，请转至第 17 小时，“使用协议和委托扩展类”，第 231 页。

当类采用协议时，该协议的方法可用于类的实例。这意味着当你调用类实例中的方法时，你可以访问其所有声明的方法以及超类中的所有方法。如果超类方法在相关实例中未被重写，则可以直接使用，因为你只需调用仅在超类中实现的方法即可访问它。对于被重写的方法，你确实需要使用 super 才能访问它们。

除了实例方法和通过超类可用的方法之外，采用的协议的方法也可用。这为你提供了两条查找可用方法的路径。你可以通过超类沿标准继承结构向上查找，也可以跳转到类可能采用的任何协议。这种结构部分设计用于处理面向对象编程中的多重继承问题，有时你希望继承各种对象的部分内容。协议实现了这种功能。

## 声明类

如果类有许多方法或实例变量，类声明可能会变得复杂，但结构始终相同。

### 编写基本类声明

先前在清单 7.1 中显示的类声明是可能的最基本类型的声明。它导入声明超类的文件或框架，然后声明类并在冒号后指定其超类：

```
#import <Foundation/Foundation.h>
```

```
@interface CurrencyConverter : NSObject
```

声明可以继续声明实例变量、属性、方法和操作。声明以

```
@end
```

结束。操作是特殊类型的方法。它们主要与 Interface Builder 配合使用。

- **转至** 有关声明实例变量、属性、方法和操作的更多信息，请参阅以下小时：
  - 第 8 小时，“在接口文件中声明实例变量”，第 111 页
  - 第 9 小时，“在接口文件中声明属性”，第 127 页
  - 第 10 小时，“在接口文件中声明方法”，第 141 页
  - 第 11 小时，“在接口文件中声明操作”，第 149 页

如果有要声明的实例变量，它们放在括号内。声明的属性、方法和操作跟在括号内的实例变量之后。因此，声明可能如下所示：

```
#import <Foundation/Foundation.h>
@interface CurrencyConverter : NSObject {
    float height; //primitive C instance variable -- not Objective-C object
}
@property (assign) UIView *viewForCurrencyRate; //declared property
- (void)alphabetizeCurrencyNamesInPlace:(NSArray *)names; //method
- (IBAction)done:(id) sender; //action
@end
```

在任何实例变量、声明的属性、方法和操作之后，声明以 @end 结束。

## 使用前向引用

除了导入框架或超类文件之外，你可能还需要在声明中引用其他类或协议。例如，如果你想声明一个包含你自己类的实例的实例变量，你需要这样写：

```
MyClass * anInstance; // instance of MyClass
```

**注意**

这会产生错误，因为 MyClass 未声明。你可以通过导入声明 MyClass 的文件（可能名为 MyClass.h）来消除错误。

虽然这消除了错误，但这并不是解决尚未声明事物的前向引用问题的最优雅方法。你可以使用 @class 指令，使你能够在声明中使用该类而不会出错。如果这样做，你的声明将如下所示：

```
#import <Foundation/Foundation.h>

@class MyClass;

@interface CurrencyConverter : NSObject {
    float height; //instance variable
    MyClass * anInstance; // instance of MyClass
}

@property (assign) UIView *viewForCurrencyRate; //declared property
- (void)alphabetizeNamesInPlace:(NSArray *)names; //method
- (IBAction)done:(id)sender; //action

@end
```

你经常需要引用尚未声明的协议，为此有可比拟的语法：

```
@protocol MyProtocol;
```

**注意**

**注意 #import、@class 和 @protocol 的放置位置**

请注意，#import、@class 和 @protocol 指令放置在 @interface 部分之外。

你的前向引用以及导入的头文件足以用于声明，但当你编写包含类文件定义的实现时，你将需要导入相应的 .m 文件。因此，在添加定义之前，请不要尝试构建项目。

