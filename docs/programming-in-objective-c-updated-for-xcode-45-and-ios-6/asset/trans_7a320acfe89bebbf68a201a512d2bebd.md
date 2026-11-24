

## 附录 B Objective-C 2.0 语言摘要

实例方法可以直接通过名称引用类的实例变量以及它继承的任何变量。如果正在定义类方法，则不能引用任何实例变量。

标识符 self 可以在方法内部用于引用调用该方法的对象——即消息的接收者。

标识符 super 可以在方法内部用于引用调用该方法的对象的父类。

如果 returnType 不是 void，则方法定义中必须出现一个或多个带有 returnType 类型表达式的 return 语句。如果 returnType 是 void，则使用 return 语句是可选的，如果使用，则不能包含要返回的值。

作为方法定义的示例，以下按照其声明定义了一个 setNumerator:andDenominator: 方法（请参阅“方法声明”部分）：

```
-(void) setNumerator: (int) n andDenominator: (int) d
{
    numerator = n;
    denominator = d;
}
```

该方法将其两个实例变量设置为提供的参数，并且不执行 return（尽管可以），因为该方法声明不返回任何值。

一维数组参数的声明不必指定数组中的元素数量。对于多维数组，除了第一个维度外，每个维度的大小都必须指定。

局部变量可以在方法内部声明，通常在方法定义的开头声明。自动局部变量在方法调用时分配，在方法退出时释放。

有关 return 语句的讨论，请参阅“return 语句”部分。

### 合成访问器方法

一般格式：

```
@synthesize property_1, property_2, ...
```

这指定应为列出的属性 property_1、property_2、... 合成方法。

列表中可以使用 property_instance_var 表示法来指定属性将与实例变量 instance_var 关联。合成的方法将基于通过先前的 @property 指令为属性声明的属性具有特性。

### 类别定义

一般格式：

```
@interface ClassName (categoryName) <protocol,...>
methodDeclaration
methodDeclaration
...
@end
```

这为由 className 指定的类定义了带有关联列出方法的 categoryName 类别。如果列出了一个或多个协议，则类别采用列出的协议。

编译器必须通过类的先前 @interface 部分声明了解 className。

你可以在任意数量的不同源文件中定义任意数量的类别。列出的方法将成为类的一部分，并由子类继承。

类别由 className/categoryName 对唯一定义。例如，在给定程序中，只能有一个 NSString (Private) 类别。但是，单个类别名称可以重复使用。因此，给定程序可以包含一个 NSString (Private) 类别和一个 NSString (Private) 类别，两个类别彼此不同。

你不需要实现你不打算使用的类别中定义的方法。

类别只能通过添加方法来扩展类的定义，或者可以覆盖类中的现有方法。它不能为类定义任何新的实例变量。

如果多个类别为同一类声明了同名方法，则不定义调用时将执行哪个方法。

例如，以下为 Complex 类定义了一个名为 ComplexOps 的类别，包含四个实例方法：

```
#import "Complex.h"
@interface Complex (ComplexOps)
-(Complex *) abs;
-(Complex *) exp;
-(Complex *) log;
-(Complex *) sqrt;
@end
```

大概，相应的实现部分会在某个地方出现，实现其中一个或多个方法：

```
#import "ComplexOps.h"
@implementation Complex (ComplexOps)
-(Complex *) abs
{
...
}
- (Complex *) exp
{
    ...
}
- (Complex *) log
{
    ...
}
- (Complex *) sqrt
{
    ...
}
@end
```

定义供其他子类实现的方法的类别称为非正式协议或抽象类别。与正式协议不同，编译器不会对遵守非正式协议进行任何检查。在运行时，对象可能会或可能不会按单个方法的基础测试对非正式协议的遵守情况。例如，一个方法在运行时可能是必需的，而同一协议中的另一个方法可能不是。

### 协议定义

### 一般格式：

```
@protocol protocolName <protocol, ...>
    methodDeclarations
optional
    methodDeclarations
required
    methodDeclarations
...
@end
```

名为 protocolName 的协议带有关联方法被定义。如果列出了其他协议，protocolName 也采用列出的协议。此定义称为正式协议定义。

如果类定义或继承了协议中声明的所有必需方法以及任何其他列出协议的所有方法，则该类符合 protocolName 协议。编译器会检查符合性，如果类不符合声明的正式协议，则会生成警告。对象可能会或可能不会在运行时测试对正式协议的符合性。

@optional 指令可以位于实现可选的方法列表之前。随后可以使用 @required 指令来恢复必须为符合协议而实现的必需方法列表。

协议通常与任何特定类无关，而是提供了一种在类之间定义共享的公共接口的方法。

### 特殊类型修饰符

协议中声明的方法参数和返回类型可以使用表 B.8 中列出的类型限定符。这些限定符用于分布式对象应用程序。

### 表 B.8 特殊协议类型限定符

| Qualifier | Meaning |
| :--- | :--- |
| in | 参数引用的对象其值将由发送方更改并（即复制）发送回接收方。 |
| out | 参数引用的对象其值将由接收方更改并发送回发送方。 |
| inout | 参数引用的对象其值将由发送方和接收方设置并来回发送；这是默认值。 |
| oneway | 它用于返回类型声明；通常（one way void）用于指定调用此方法的方不必等待返回值——即，该方法可以异步执行。 |
| bycopy | 参数或返回值将被复制。 |
| byref | 参数或返回值按引用传递而不复制。 |

### 对象声明

一般格式：

```
className * var1, * var2, ... ,
```

这将 var1、var2、... 定义为 className 类的对象。请注意，这声明了指针变量，并不为每个对象中包含的实际数据保留空间。声明

```
Fraction *myFract;
```

将 myFract 定义为 Fraction 对象，或者从技术上讲，作为指向它的指针。要为 Fraction 的数据结构分配实际空间，通常会在类上调用 alloc 或 new 方法，例如：

```
myFract = [Fraction alloc];
```

这会为 Fraction 对象及其指针保留足够的空间，并将其分配给 myFract。变量 myFract 通常被称为对象或 Fraction 类的实例。由于根对象中定义了 alloc 方法，新分配的对象的所有实例变量都设置为 0。但是，这并不意味着对象已被正确初始化，在使用对象之前应在对象上调用初始化方法（如 init）。

由于 myFract 变量已被明确声明为 Fraction 类的对象，因此该变量被认为是静态类型的。编译器可以通过查阅类定义来检查静态类型变量的使用是否一致，以正确使用方法及其参数和返回类型。

### id 对象声明

一般格式：

```
id <protocol,...> var1, var2, ... ,
```

这将 var1、var2、... 声明为符合尖括号中列出的协议的不确定类的对象。协议列表是可选的。

任何类的对象都可以赋值给 id 变量，反之亦然。如果列出了一个或多个协议，编译器会检查在任何声明的变量上使用的列出协议中的方法是否以一致的方式使用——即，与正式协议中声明的方法的参数和返回类型一致。

例如，在语句中

```
id <MathOps> number;
```

```
...
```

```
result = [number add: number2];
```

编译器检查 MathOps 协议是否定义 add: 方法。如果是，它会进一步检查该方法的参数和返回类型是否一致。

