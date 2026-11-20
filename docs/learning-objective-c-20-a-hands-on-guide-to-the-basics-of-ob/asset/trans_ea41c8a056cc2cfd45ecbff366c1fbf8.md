

在这本书中查看其输出结果。class-dump 是一个命令行程序，你在终端窗口中使用以下命令运行它：

```
class-dump executable name
```

如果你一直在使用 Xcode，项目的可执行文件与项目同名，并且位于项目目录内的 build/{配置名称} 目录中。默认配置名称为 Debug，因此除非你创建了不同的配置，否则可执行文件将位于项目目录的 build/Debug 子目录中。

*本页故意留空*

## 属性

最常见的编程任务之一是设置或获取对象实例变量中保存的值。虽然在某些情况下可以直接访问实例变量，但这样做是不良做法。访问实例变量的正确方法是编写访问器方法。设置实例变量值的访问器方法称为 setter，返回实例变量值的访问器方法称为 getter。

例如，如果你的对象有整数实例变量 numberOfDogs，你应该声明并实现以下两个方法：

```
- (int) numberOfDogs; // returns the current value
- (void) setNumberOfDogs:(int) newNumberOfDogs; // sets a new value
```

> **注意**
> 
> 将 getter 命名为 `instanceVariableName`、将 setter 命名为 `setInstanceVariableName` 是一种约定，而非 Objective-C 语言的要求。但你应该学会遵循这一约定，因为某些高级 Cocoa 特性（例如键值编码）依赖于该约定。键值编码允许你使用 NSString 键来标识被访问的变量，从而设置和获取实例变量的值。
> 
> 键值编码在 Aaron Hillegass 所著的 *Mac OS X 第三版 Cocoa 编程*（Addison-Wesley, 2008）一书的第 7 章（“键值编码：键值观察”）中有所介绍。

使用访问器的一个缺点是编写起来很乏味，尤其是当类拥有大量实例变量时。Objective-C 2.0 引入了一种名为 declared properties 的新特性。它添加了两条新语句，以减少编写和实现访问器所需的工作量：

- @property 提供了一种声明访问器方法的简写方式。
- @synthesize 语句会让编译器为你生成指定的访问器方法。

> **注意**
> 
> Apple 将该特性称为“声明属性”，但为了简洁，本章余下部分将使用更简单的“属性”。

本章首先演示如何不正确地访问实例变量，然后展示编写访问器方法的正确方式。本章接着详细介绍新的 declared properties 特性。它涵盖如何声明属性、如何让编译器为你创建访问器方法，以及在什么情况下你可能希望放弃这种便利而亲自编写访问器。本章的最后一部分介绍了点语法，这是 Objective-C 2.0 的另一项新特性。点语法为使用传统的带括号消息表达式来调用访问器方法提供了一种替代方案。

### 在对象外部访问实例变量（不要这样做）

假设你被要求构建一个跟踪公司员工的业务系统的一部分。首先从一个非常简单的员工模型开始，该模型存储员工的姓名、ID 号、主管和薪水。

清单 12.1 展示了一个 Employee 类，它声明了用于保存此信息的实例变量。

```
Listing 12.1 Employee.h
@interface Employee : NSObject
{
    int employeeNumber;
    NSString *name;
    Employee *supervisor;
    int salary;
}

...

@end
```

假设你想使用此类的实例来计算年度总薪资。（你为一家负责任的公司工作，管理层想看看公司是否有足够的资金度过这一年。）一个从 C 语言转过来、刚学习面向对象编程的人可能会诱惑在求和总薪资的循环中直接访问 salary 实例变量，如清单 12.2 所示。

```
Listing 12.2 Accessing an Instance Variable Outside of an Object
NSArray *allEmployees = // ...
int payroll = 0;

for (Employee *employee in allEmployees)
{
    payroll += employee->salary; // BAD PRACTICE!
}
```

请不要这样做。从技术上讲这是可行的，但按照目前的情况，你会收到编译器警告，因为 `Employee` 类中的实例变量默认是 `@protected` 的。（请记住，`@protected` 变量只能由属于该类或其子类的方法访问。）你甚至可以通过进入 `Employee.h` 并将实例变量声明为 `@public` 来消除警告，但这是一种糟糕的做法。

面向对象编程的原则之一是封装。你应该能够在不了解 `Employee` 对象内部工作原理的情况下使用它。这样，如果类的实现发生变化，使用该类的代码就不会出错。

### 声明和实现访问器

因为你不会直接访问 `Employee` 实例的实例变量，所以你必须编写一些访问器方法（即 setter 和 getter）来操作实例变量。清单 12.3 显示了 `Employee.h` 的修订版本，其中添加了访问器方法的声明。

```
Listing 12.3 Employee.h (Accessors)

@interface Employee : NSObject
{
    int employeeNumber;
    NSString *name;
    Employee *supervisor;
    int salary;
}

- (void) setName:(NSString *) newName;
- (NSString *) name;
- (void) setSupervisor:(Employee *) newSupervisor;
- (Employee *) supervisor;
- (void) setSalary:(int) newSalary;
- (int) salary;

...

@end
```

请注意，`employeeNumber` 实例变量没有 setter。员工的薪水、主管甚至姓名都可能发生变化，但据推测员工编号在人被雇佣时分配，并且永远不会更改。（`employeeNumber` 实例变量在创建 `Employee` 实例时在 `init` 方法中初始化。）

1. 尝试直接访问 `@protected` 实例变量应该是一个错误，但当前版本的编译器只会给出一个警告，并附注未来它将成为一个错误。

### 访问器的形式

getter 的典型形式只是返回实例变量，如清单 12.4 所示。

```
Listing 12.4 Form of a getter

- (Employee *) supervisor
{
    return supervisor;
}
```

在大多数情况下，存储在实例变量中的对象在存储时应被 retain，在被新对象替换时应被 release。实现此目的的 setter 典型形式如清单 12.5 所示。

```
Listing 12.5 Form of a setter using retain

- (void) setSupervisor:(Employee *) newSupervisor
{
    [newSupervisor retain];
    [supervisor release];
    supervisor = newSupervisor;
}
```

向存储在 `supervisor` 中的当前对象发送 `release` 消息，以平衡其在存储时收到的 `retain` 消息。前面代码中语句的顺序很重要。如果 `supervisor` 和 `newSupervisor` 是同一个对象，在 retain `newSupervisor` 之前 release `supervisor` 可能会导致对象在被 retain 之前被 deallocated。这会在 `supervisor` 中存储一个指向已 deallocated 对象的指针，如果 `supervisor` 后来在消息表达式中作为接收者使用，将导致崩溃。

在某些情况下，你可能希望存储对象的副本，而不是 retain 它。当你想要保存对象当前状态的快照时，就会这样做。使用 copy 的 setter 形式如清单 12.6 所示。

```
Listing 12.6 Form of a setter using copy

- (void) setName:(NSString *) newName
{
    NSString *tmp = name;
    name = [newName copyWithZone: nil];
    [tmp release];
}
```

> **注意**
> 
> 你必须确保所复制的任何对象都属于实现 copyWithZone: 的类。

简单访问器的形式只是样板代码，但样板代码可能非常多。仅为 Employee 类中的四个变量实现访问器的代码就占据了近整整一页。Objective-C 2.0 的新 Properties 特性在许多情况下消除了这种繁琐工作，如你在下一节中将看到的。

### 使用属性的访问器

前一节中的 Employee 类可以重新编写，使用 @property 语句在接口部分声明访问器，并使用 @synthesize 指令在实现部分告诉编译器创建其实现。清单 12.7 显示了修订后的接口部分。更改以粗体显示。

清单 12.7 使用 @property 语句编写的 Employee.h

```
#import <Foundation/Foundation.h>

@interface Employee : NSObject
{
    int employeeNumber;
    NSString *name;
    Employee *supervisor;
    int salary;
}

@property (nonatomic, readonly) int employeeNumber;
@property (nonatomic, retain) NSString *name;
@property (nonatomic, retain) Employee *supervisor;
@property (nonatomic, assign) int salary;

...

@end
```

@property 语句替换了访问器方法的声明。这是一种改进。代码更少：一行代码同时声明 getter 和 setter（如果有的话）。它也更易于阅读，而且作为额外的好处，它包含了一些关于访问器如何构建的信息。（不同的属性——即括号中的项目——将在下一节中介绍。）

真正令人惊讶的是实现文件中的代码量，如清单 12.8 所示。

