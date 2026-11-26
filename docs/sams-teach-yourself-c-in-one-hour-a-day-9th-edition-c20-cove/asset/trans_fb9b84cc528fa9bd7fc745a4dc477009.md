

```
3: private:
4:     T* rawPtr;
5: public:
6:     smart_pointer(T* pData) : rawPtr(pData) { // constructor
7:     ~smart_pointer() {delete rawPtr;} // destructor
8:
9:     // copy constructor
10:     smart_pointer(const smart_pointer & anotherSP);
11:     // copy assignment operator
12:     smart_pointer& operator=(const smart_pointer& anotherSP);
13:
14:     T& operator*() const // dereferencing operator
15:     {
16:         return *(rawPtr);
17:     }
18:
19:     T* operator->() const // member selection operator
20:     {
21:         return rawPtr;
22:     }
23: };
```

## 输出

这段代码片段不产生任何输出

## 分析

本示例说明了 * 和 -> 两个运算符的实现，分别在第 14 至 17 行和第 19 至 22 行声明，它们帮助该类以传统意义充当指针。例如，要在 Tuna 类的对象上使用智能指针，可以这样实例化：

```
smart_pointer<Tuna> smartTuna(new Tuna);
smartTuna->Swim();
// Alternatively:
(*smartTuna).Swim();
```

smart_pointer 类并未显示或实现任何能让该指针类变得非常智能或使其使用比传统指针更有益的功能。如第 6 行所示，构造函数接受一个指针，并将其保存为 smart_pointer 类中的内部指针对象。析构函数释放此指针，从而实现自动内存释放。

## 注意

真正使智能指针“智能”的实现是拷贝构造函数、赋值运算符和析构函数的实现。它们决定了智能指针对象在跨函数传递、赋值或超出作用域（即被销毁）时的行为。因此，在查看完整的智能指针实现之前，你应该了解一些智能指针类型。

## 智能指针类型

内存资源的管理（即所实现的所有权模型）是智能指针类彼此区别的关键。智能指针决定在复制和赋值资源时如何处理该资源。最简单的实现往往会导致性能问题，但最快的实现可能并不适合所有应用。因此，在使用智能指针之前，了解其工作原理非常重要。

智能指针按其内存资源管理策略分类：

- 深拷贝
- 写时复制（COW）
- 引用计数
- 引用链接
- 销毁性拷贝

在学习 C++ 标准库提供的智能指针 `std::unique_ptr` 之前，让我们简要了解一下每种策略。

### 深拷贝

在实现深拷贝的智能指针中，每个智能指针实例都持有所管理对象的完整副本。每当复制智能指针时，所指向的对象也会被复制（因此称为深拷贝）。当智能指针超出作用域时，它会释放所指向的内存（通过析构函数）。

虽然按值传递对象时深拷贝智能指针似乎并不有用，但其优势在处理多态对象时变得明显，因为它可以避免对象切片，如下所示：

```
// Example of Slicing When Passing Polymorphic Objects by Value
// Fish is a base class for Tuna and Carp, Fish::Swim() is virtual
void MakeFishSwim(Fish aFish)     // attention: parameter type
{
    aFish.Swim();     // virtual function
}

// ... Some function
Carp freshWaterFish;
MakeFishSwim(freshWaterFish);     // Carp will be 'sliced' to Fish
```

```
// Slicing: only the Fish part of Carp is copied and passed

Tuna marineFish;
MakeFishSwim(marineFish); // Slicing again
```

您可以通过选择深拷贝智能指针来解决切片问题，如清单 26.2 所示。

## 输入

## 清单 26.2 使用深拷贝智能指针按基类类型传递多态对象

```
0: template <typename T>
1: class deepcopy_smart_ptr
2: {
3: private:
4:     T* object;
5: public:
6:     //... other constructor functions
7:
8:     // copy constructor of the deepcopy pointer
9:     deepcopy_smart_ptr(const deepcopy_smart_ptr& source)
10:     {
11:         // Clone() is virtual: ensures deep copy of Derived class object
12:         object = source->Clone();
13:     }
14:
15:     // copy assignment operator
16:     deepcopy_smart_ptr& operator=(const deepcopy_smart_ptr& source)
17:     {
18:         if(object)
19:             delete object;
20:
21:         object = source->Clone();
22:     }
23: }
```

## 输出

这段代码片段不产生任何输出

## 分析

如您所见，deepcopy_smart_ptr 在第 9 至 13 行实现了拷贝构造函数，允许通过类需要实现的 Clone() 函数对多态对象进行深拷贝。同样，它在第 16 至 22 行实现了拷贝赋值运算符。为简化起见，本示例中假设基类 `Fish` 实现的虚函数名为 `Clone()`。通常，实现深拷贝模型的智能指针会将此函数作为模板参数或函数对象提供。

因此，智能指针作为基类类型 `Fish` 的指针传递：

```
deepcopy_smart_ptr<Carp> freshWaterFish(new Carp);
MakeFishSwim(freshWaterFish); // Carp will not be 'sliced'
```

智能指针构造函数中实现的深拷贝机制会启动，以确保传递的对象不会被切片，尽管语法上目标函数 `MakeFishSwim()` 只需要其基类部分。

深拷贝机制的缺点是性能。对于某些优势来说，这可能不是问题，但对于许多其他情况，它可能会阻止程序员在应用程序中使用智能指针。相反，程序员可能只是将基类型指针（传统指针，`Fish`）传递给 `MakeFishSwim()` 等函数。其他指针类型尝试以各种方式解决这个性能问题。

### 写时复制

写时复制（COW，如其常见称呼）是一种机制，旨在通过在首次尝试写入对象之前共享指针来优化深拷贝智能指针的性能。在首次尝试调用非 `const` 函数时，COW 指针通常会创建调用非 `const` 函数的对象的副本，而指针的其他实例则继续共享源对象。

COW 拥有其众多拥护者。对于坚信 COW 的人来说，在 `const` 和非 `const` 版本中实现 `=` 和 `->` 运算符是 COW 指针功能的关键。后者会创建副本。

> ### 提示
> 
> 当您选择遵循 COW 哲学的指针实现时，请确保在使用该实现之前了解其实现细节。否则，您可能会陷入副本过少或副本过多的境地。

### 引用计数智能指针

引用计数是一种机制，用于跟踪对象的用户数量。当计数减少到零时，对象会被释放。引用计数是一种非常好的机制，可在不复制对象的情况下共享对象。

此类智能指针在被复制时，需要增加相关对象的引用计数。至少有两种流行的方法来维护此计数：

- 在被指向的对象中维护引用计数
- 由指针类在共享对象中维护引用计数

第一种变体（引用计数在对象中维护）称为侵入式引用计数，因为对象需要被修改。在这种情况下，对象会维护、增加并向任何管理它的智能指针类提供引用计数。第二种变体（引用计数在共享对象中维护）是一种机制，智能指针类可以在自由存储区（例如动态分配的整数）上保留引用计数，并在复制时由拷贝构造函数递增此值。

引用计数机制要求您仅使用智能指针，不依赖任何原始指针副本。指向由引用计数智能指针管理的对象的原始指针，在智能指针释放对象时可能会导致问题。原始指针将继续指向不再有效的内存部分。同样，引用计数可能会导致其特有的问题：两个对象互相持有指针，由于循环依赖使其引用计数保持在最小值 1，因此永远不会被释放。

## 提示

`std::shared_ptr` 是一种流行的引用计数智能指针，它保留所指向对象的共享所有权（即该对象被管理）。`std::weak_ptr` 通常与 `shared_ptr` 一起使用——`weak_ptr` 持有对对象的弱引用——也就是说，它可以用于查看对象，但不能用于执行需要所有权的操作。因此，通过 `weak_ptr` 观察的对象可能会被其他人删除。要获得对象的临时所有权，必须先将 `weak_ptr` 转换为 `shared_ptr`。

### 引用链接智能指针

引用链接智能指针是不主动计算使用对象的引用数量的智能指针；相反，它们只需要知道引用数量何时降至零，以便释放对象。

这些智能指针被称为引用链接，因为其实现基于双向链表。当您通过复制现有智能指针创建新智能指针时，副本会被追加到列表中。当智能指针超出作用域或被销毁时，析构函数会将智能指针从此列表中取消索引。引用链接也会受到循环依赖问题的影响，该问题也会影响引用计数指针。

### 销毁性拷贝

销毁性拷贝是一种机制，智能指针在复制时，将所处理对象的完整所有权转移给目标，并将自身重置：

```
destructive_copy_smartptr<SampleClass> smartPtr(new SampleClass());
```

