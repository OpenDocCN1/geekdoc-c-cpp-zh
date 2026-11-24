

那里使用的日期/时间格式说明符与其他语言中的兼容。我假设你们中的一些人发现整个 std::format 语法很熟悉。原因是该语法大部分借鉴自 Python，但 C# 也有等效的字符串格式化方式。

## 要点笔记

- std::format 为我们提供了具有格式字符串清晰度的类型安全格式化。我们可以使用 iostream 输出结果。
- 格式化参数可以重复使用。
- 使用 std::format_to_n，我们可以将字符串格式化到现有缓冲区中，无需额外内存分配。
- 仅在配合 std::back_inserter 使用 std::format_to_n 以防止缓冲区溢出。
- 可以通过特化 std::formatter<T> 将自定义类型注册到 std::format。
- 我们可以拥有一组丰富的自定义说明符。

## 第 6 章

### 三向比较：简化你的比较

前面的章节展示了 C++20 提供的一些巨大改进。在本章中，我将介绍新的太空船运算符，它可以帮助我们在定义比较时编写更少的代码。编写比较变得更加容易，并且默认更加正确。

“太空船”这个名称来源于该运算符的外观：<=>。该运算符看起来像著名太空电影系列中的星际战斗机之一。该运算符并非全新事物；其他语言中也有类似的东西。对于 C++，它有助于遵循编写更少代码并让编译器完成工作的原则。

C++ 是一种允许开发者编写更少代码的语言。例如，我们不需要在每个方法前或每个成员访问时编写 this。构造函数和析构函数的调用会根据某些规则在后台自动发生。借助 C++11 = default，我们可以请求编译器为特殊成员函数提供默认实现，即使在正常情况下编译器不会这样做。无需编写特殊成员函数（即使只是简单的默认构造函数），是我认为非常有价值的事情。

至少有一个阴暗角落，编译器没有以同样的程度帮助我们。过去，每当有一个类需要比较运算符时，我们都需要提供实现。当然，如果存在某种特殊业务逻辑，那么这样做是合理的，编译器无法知晓。然而，考虑一个基本情况：你需要提供一个执行特殊操作的 operator==。出于一致性考虑，你通常也会提供 operator!=。但其实现是什么呢？嗯，在我记得的所有情况下，实现都是这个：

```
bool operator==(const T& t) { return *this == t; }
```

这难道不有点令人难过吗？这不是特殊代码。它绝对是平凡的，但却必须被编写、审查和维护。让我们看看 C++20 如何处理这个角落。

### 6.1 编写具有相等比较功能的类

让我们先想象我们需要编写某种医疗应用程序。每当你进入医院时，都会通过一个唯一的医疗记录号（MRN）来识别你。在你整个住院期间都会使用这个号码来识别你，因为你的全名可能不是唯一的。即使是我的名字在德国也不常见。我兄弟也是如此。我们专注于 MRN 类的实现。目前，我们不关心所有访问函数，只关心一个持有实际值的数据成员的类。它应当是可默认构造的，并且可以通过 uint64_t 构造，uint64_t 是存储 MRN 值的内部类型。实现 MedicalRecordNumber 类可以如下所示：

```
class MedicalRecordNumber {
public:
    MedicalRecordNumber() = default;
    explicit MedicalRecordNumber(uint64_t mrn)
        : mMRN(mrn)
    {
    }

private:
    uint64_t mMRN;
};
```

当然，我们希望两个 MRN 可以相互比较。它们要么相等，意味着是同一位患者，要么不相等，如果两个号码属于不同的患者。不同 MRN 之间不应有顺序，因为它们是以未知顺序生成的，以防止恶意行为。目前为止定义的类对象无法与任何东西进行比较。下面这段测试两个对象是否代表同一人的平凡代码无法编译：

```
MedicalRecordNumber mrn0{};
MedicalRecordNumber mrn1{3};
const bool sameMRN = mrn0 == mrn1;
```

编译器不知道如何将 MedicalRecordNumber 与 MedicalRecordNumber 进行比较。在类中添加成员函数 operator== 可以使前面的示例正常工作。

```
bool operator==(const MedicalRecordNumber& other) const
{
    return other.mMRN == mMRN;
}
```

这样一来，之前的比较就可以工作了。但为了让不等于（!=）也能工作，我们还需要为其提供一个运算符：

```
bool operator!=(const MedicalRecordNumber& other) const
{
    return !(other == *this);
}
```

### 6.1.1 比较不同类型

目前为止我们所做的，添加并实现 operator==，仍然很简单。现在，假设 MRN 还应能与普通的 uint64_t 进行比较。这要求我们再编写一对相等运算符。然而，这还不是全部。让我们思考一下可能存在哪些比较组合。我们希望将 MRN 对象与普通类型 uint64_t 进行比较。反过来呢？当然，那也应该可以工作。这是一致的行为。用代码来说，下面的内容应该可以编译：

```
const bool sameMRNA = mrn0 == 3ul;
const bool sameMRNB = 3ul == mrn0;
```

这意味着我们需要向类中添加 4 个额外函数（2 个用于 ==，2 个用于 !=），总共 6 个专门用于相等比较的方法。2 个用于 ==，2 个用于 !=。最终结果如下：

```
// The initial member functions
bool operator==(const MedicalRecordNumber& other) const
{
    return mMRN == other.mMRN;
}

bool operator!=(const MedicalRecordNumber& other) const
{
    return !(*this == other);
}

// The additional overloads for uint64_t
friend bool operator==(const MedicalRecordNumber& rec,
                       const uint64_t& num)
{
    return rec.mMRN == num;
}

friend bool operator!=(const MedicalRecordNumber& rec,
                       const uint64_t& num)
{
    return !(rec == num);
}

// The additional overloads with swapped arguments for uint64_t
friend bool operator==(const uint64_t& num,
                       const MedicalRecordNumber& rec)
{
    return (rec == num);
}

friend bool operator!=(const uint64_t& num,
                       const MedicalRecordNumber& rec)
{
    return !(rec == num);
}
```

除了最初的两个方法外，我们还需要定义为友元函数的两个额外重载，以及针对交换参数的另外两个重载。样板代码大幅增加了。

> 友元技巧
>
> 这里使用友元函数的原因不仅仅是让 == 和 != 工作，还包括与 uint64_t 的比较。如果没有这个友元技巧，下面的代码可以编译：
> const bool sameMRN = mrn == 3ul;
> 但反过来就不行：
> const bool sameMRN = 3ul == mrn;
> 当运算符作为接受两个参数的友元时，它们会在参数相关查找（ADL）期间被考虑，因为比较对象之一的类型是 MedicalRecordNumber。

### 6.1.2 使用运算符反向、重写和 =default 减少手写代码

你喜欢编写这样的代码吗？此时，我们有 6 个比较函数，其中 4 个是简单的重定向。C++20 允许我们在此处也应用 =default（这是 C++11 引入的），请求编译器填空。这使得代码短得多：

```
bool operator==(const MedicalRecordNumber& other) const =
    default;
bool operator==(const uint64_t& other) const
{
    return other == mMRN;
}
```

从六个函数减少到两个，我们可以通过使用 =default 请求编译器提供其中一个函数供使用。我认为这是一种

