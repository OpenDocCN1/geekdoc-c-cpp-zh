

## Lab Review

- 如果你为事件定义了委托，什么时候应该使用 EventArgs 类？
- 定义 On 方法来引发事件有什么优势？
- 公开委托实例与公开事件的主要区别是什么？
- 当你定义 Lambda 表达式时，对输入参数使用类型推断有哪些规则？

## Review Questions

- 1. 如果你为事件定义了委托，什么时候应该使用 EventArgs 类？
- 2. 定义 On 方法来引发事件有什么优势？
- 3. 公开委托实例与公开事件的主要区别是什么？
- 4. 当你定义 Lambda 表达式时，对输入参数使用类型推断有哪些规则？

## Module Review and Takeaways

- Review Questions
- Best Practices

## Review Questions

- 1. 什么情况下使用 Lambda 表达式可能不合适？
- 2. 如果方法仅原生支持同步调用，如何异步调用该方法？
- 3. Lambda 表达式可以使用 Lambda 表达式外部声明的变量吗？

## Best Practices Related to Using Delegates

为你自己的工作场景补充或修改以下最佳实践：

- 尽可能使用 .NET Framework 中定义的委托类型，而不是开发自定义委托类型。
- 在适当的情况下使用委托异步调用同步方法；但是，如果你能比使用委托语法更高效地实现方法的异步版本，则不应从类型中省略异步方法。

## Best Practices Related to Using Lambda Expressions

为你自己的工作场景补充或修改以下最佳实践：

- 仅在只使用一次方法时才使用 Lambda 表达式。如果你正在编写重复的 Lambda 表达式，通常应改用命名方法。
- 不要在 Lambda 表达式中更改对象的状态。尽可能编写没有副作用的 Lambda 表达式。
- 避免引用 Lambda 表达式作用域之外定义的变量。

## Best Practices Related to Using Events

为你自己的工作场景补充或修改以下最佳实践：

- 使用标准事件签名。
- 使用受保护的虚方法来引发事件。
- 引发事件时不要将 null 作为参数传递。

## Module 12

## Using Collections and Building Generic Types

Contents:

- Lesson 1: Using Collections 12-4
- Lab A: Using Collections 12-22
- Lesson 2: Creating and Using Generic Types 12-28
- Lesson 3: Defining Generic Interfaces and Understanding Variance 12-42
- Lesson 4: Using Generic Methods and Delegates 12-56
- Lab B: Building Generic Types 12-69

## Module Overview

- Using Collections
- Creating and Using Generic Types
- Defining Generic Interfaces and Understanding Variance
- Using Generic Methods and Delegates

在本课程中，你已经了解如何为应用程序开发类型，并通过使用命名实例或将多个实例存储在数组中来创建类型的实例。开发应用程序时，你通常需要创建多个类型的实例。但是，你可能不想为每个实例指定特定名称，并且可能需要比使用数组所能实现的更大灵活性。在本模块中，你将了解集合类以及如何使用它们来比简单数组具有更大的灵活性。

基本集合类引入了一个新问题。作用于其他类型的类通常不是类型安全的。例如，许多集合类经常使用 Object 类型来存储项，然后必须将其转换回原始类型才能使用。程序员有责任确保执行正确的转换，并且通过将项转换为错误类型很容易引入错误。本模块介绍泛型以及如何使用泛型类来保持类型完整性并避免与缺乏类型安全相关的问题。

## Objectives

完成本模块后，你将能够：

- 使用集合类。
- 定义和使用泛型类型。
- 定义泛型接口并解释协变和逆变的概念。
- 定义和使用泛型方法和委托。

## Lesson 1

### Using Collections

- What Is a Collection?
- Using Collection Classes
- Iterating Through a Collection
- Common Collection Classes
- Using Collection Initializers
- Demonstration: Using Collections

你已经了解如何使用数组来聚合数据并存储多个相关对象实例。数组很有用，但它们有局限性。例如，创建后很难调整大小，并且访问数组中项的方式可能无法反映现实世界的工作方式。集合更加灵活。在添加或删除数据时，它们可以动态调整自身大小，并提供一系列可用于访问其所持项的策略。

本课将向你介绍集合，并描述如何在应用程序中使用它们。

### Objectives

完成本课后，你将能够：

- 描述集合的用途。
- 描述集合类的工作原理。
- 描述 Microsoft® .NET Framework 中的常见集合类。
- 解释集合初始化器。

## What Is a Collection?

![](img/06cc4e6b37c2a080ee3dc3caf42c1d8c_167_0.png)

- 集合中的项通过使用 System.Object 类型来引用
- 集合自动管理空间

### Key Points

集合是一种聚合对象的类型；它充当一组对象的容器。你可以创建集合类的实例并将对象添加到集合中。然后，可以使用集合类提供的方法访问这些项。集合类看起来可能与数组相似，但实际上，集合类的用途与数组不同，并且在大多数情况下要灵活得多。

定义数组时，你需要指定数组存储的数据类型和数组的大小。数组是类型安全的，但有一个重大局限性；定义数组时，必须指定数组可以容纳多少项。提前确定此数量可能不容易。如果指定的数组过大，将使用过多内存；如果指定的数组过小，将耗尽空间。当确切知道需要存储多少值时，数组效果很好。

集合要灵活得多。创建集合类的实例时，不需要指定集合的大小。集合会根据其存储的数据量动态增长和缩小。这种动态空间管理使集合非常强大；如果使用数组而不是集合并且需要调整数组大小，则需要编写大量代码来管理数组大小。数组的缺点是与执行动态内存管理相关的开销。但是，在初始化数组时，可以在一定程度上减轻这种开销，你可以指定一个与应用程序最常见要求相匹配的初始大小。

## Object Types in Collections

使用数组存储多个对象时，你会明确指定要在数组中存储的数据类型。例如，你可能有一个整数数组或一个字符串数组。在数组中存储值或从数组中检索值时，它是严格类型安全的。如果尝试存储或检索错误类型的数据，编译器会检测到此问题并报错失败。

使用集合时，不需要指定要存储的数据类型。集合类使用 System.Object 类型存储对其他对象的引用。此功能使你能够构建存储混合类型的集合；例如，你可以在同一集合中存储字符串对象和 int 值。从集合中检索项时，必须将项转换为适当的类型。

## Dimensions in Collections and Arrays

定义数组时，可以指定它具有多个维度。集合没有维度。但是，可以通过在集合中存储集合来模拟多维集合。

Question: 你正在开发一个应用程序，该应用程序维护设备采集的 10 个读数的滚动缓冲区。你会使用数组还是集合来存储这些值？

