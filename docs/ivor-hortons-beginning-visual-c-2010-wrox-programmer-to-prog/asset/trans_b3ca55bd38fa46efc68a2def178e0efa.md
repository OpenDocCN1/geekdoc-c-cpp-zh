

虽然此功能的原始实现并非理想方案，但我们还是使用它，以避免使类过于复杂。更好的版本需要检查操作数是否具有相同尺寸的面，如果有，则沿这些面进行连接，但编写那样的代码可能会变得有些混乱。当然，如果这是一个实际应用，以后可以开发更好的加法操作来替换现有版本，而使用原始版本编写的任何程序仍然可以不做更改地运行。将接口与其实现分离是良好 C++ 编程的关键。

请注意，我方便地忘记了减法运算符。这是一种明智的疏忽，旨在避免实现它所固有的复杂性。如果你对此非常热衷，并认为这是一个合理的想法，可以尝试一下——但你需要决定当结果具有负体积时该怎么做。如果你允许这个概念，你需要确定哪个或哪些盒子维度应为负，以及在后续操作中如何处理这样的盒子。

乘法操作非常简单。它表示创建一个盒子来容纳 n 个盒子的过程，其中 n 是乘数。最简单的解决方案是取要打包对象的 `m_Length` 和 `m_Width`，并将高度乘以 n 以得到新的 CBox 对象。你可以通过检查乘数是否为偶数来使其更聪明一些，如果是，则通过将 `m_Width` 值加倍并仅将 `m_Height` 值乘以 n 的一半，将盒子并排堆叠。该机制在图 8-6 中有所说明。

![](img/cd2ccde59e96c04ece6f9813fb59cffa_531_0.png)

当然，你不需要检查新对象中长度和宽度哪个更大，因为构造函数会自动处理。你可以将 `operator*()` 函数的版本编写为成员函数，左操作数为 CBox 对象：

```cpp
// CBox multiply operator this*n
CBox operator*(int n) const
{
    if(n % 2)
        return CBox(m_Length, m_Width, n*m_Height);    // n odd
    else
        return CBox(m_Length, 2.0*m_Width, (n/2)*m_Height); // n even
}
```

在这里，你使用 `%` 运算符来确定 n 是偶数还是奇数。如果 n 是奇数，`n % 2` 的值为 1，if 语句为真。如果是偶数，`n % 2` 为 0，语句为假。

你现在可以在左操作数为整数的版本实现中使用刚刚编写的函数。你可以将其编写为普通非成员函数：

```cpp
// CBox multiply operator n*aBox
CBox operator*(int n, const CBox& aBox)
{
    return aBox*n;
}
```

乘法操作的这个版本只是颠倒了操作数的顺序，以便直接使用之前的函数版本。这样就完成了你为 CBox 对象定义的一组算术运算符。你现在可以查看两个分析运算符函数，`operator/()` 和 `operator*()`。

## 分析 CBox 对象

正如我所说，除法操作将确定与右操作数指定的相同的 CBox 对象有多少个可以容纳在左操作数指定的 CBox 对象中。为了保持相对简单，假设所有 CBox 对象都正确放置，即高度维度垂直。还假设它们都以相同方式放置，以便它们的长度维度对齐。如果没有这些假设，情况可能会变得相当复杂。

然后问题将归结为确定有多少个右操作数对象可以放置在单层中，然后决定可以在左操作数 CBox 内部堆叠多少层。

你可以像这样将其编码为成员函数：

```cpp
int operator/(const CBox& aBox) const
{
    int tc1 = 0;    // Temporary for number in horizontal plane this way
    int tc2 = 0;    // Temporary for number in a plane that way

    tc1 = static_cast<int>((m_Length / aBox.m_Length)) *
          static_cast<int>(m_Width / aBox.m_Width);    // to fit this way
    tc2 = static_cast<int>((m_Length / aBox.m_Width)) *
          static_cast<int>(m_Width / aBox.m_Length); // and that way

    // Return best fit
    return static_cast<int>((m_Height / aBox.m_Height) * (tc1 > tc2 ? tc1 : tc2));
}
```

该函数首先确定有多少个右操作数 CBox 对象可以放入一层中，其长度与左操作数 CBox 的长度维度对齐。这存储在 tc1 中。然后你计算有多少个可以放入一层中，右操作数 CBox 的长度位于左操作数 CBox 的宽度维度中。最后，你将 tc1 和 tc2 中较大的一个乘以可以堆叠的层数，并返回该值。该过程在图 8-7 中有所说明。

![](img/cd2ccde59e96c04ece6f9813fb59cffa_533_0.png)

如下所示，在 aBox 内容纳若干 bBox 对象时，有两种可能的矩形排列方式。

![](img/cd2ccde59e96c04ece6f9813fb59cffa_533_1.png)

## 图 8-7

考虑两种可能性：将 bBox 放入 aBox，其长度与 aBox 的长度对齐，然后将 bBox 的长度与 aBox 的宽度对齐。你可以从图 8-7 中看到，最佳堆叠结果来自旋转 bBox，使其宽度能整除 aBox 的长度。

另一个分析运算符函数 `operator*()`，用于获取已打包 aBox 中的空闲体积，更简单，因为你可以使用刚刚编写的运算符来实现它。你可以将其编写为普通全局函数，因为你不需要访问类的私有成员。

```cpp
// Operator to return the free volume in a packed box
double operator*(const CBox& aBox, const CBox& bBox)
{
   return aBox.Volume() - ((aBox/bBox)*bBox.Volume());
}
```

使用现有类函数，此计算非常容易得出。结果是大盒子 aBox 的体积减去可以存储在其中的 bBox 盒子的体积。打包到 aBox 中的 bBox 对象数量由表达式 `aBox/bBox` 给出，该表达式使用之前的重载运算符。你将此乘以 bBox 对象的体积，以得到要从大盒子 aBox 的体积中减去的体积。

这就完成了类接口。显然，对于生产问题求解器来说，可能还需要更多函数，但作为一个有趣的工作模型，演示如何为特定类型的问题生成类，它已经足够了。现在你可以继续在实际问题上尝试一下。

## 试一试：使用 CBox 类的多文件项目

在实际开始编写使用 CBox 类及其重载运算符的代码之前，首先需要将类定义组织成一个完整的整体。你将采用与之前看到的相当不同的方法，即为项目编写多个文件。你还将开始使用 Visual C++ 2010 提供的用于创建和维护类代码的设施。这意味着你要做的工作会少一些，但也意味着代码在某些地方会略有不同。

首先创建一个名为 Ex8_11 的新 WIN32 控制台应用程序项目，并检查“空项目”应用程序选项。如果你选择“类视图”选项卡，你将看到图 8-8 所示的窗口。

![](img/cd2ccde59e96c04ece6f9813fb59cffa_534_0.png)

这显示了项目中所有类的视图，但目前这里暂时没有。虽然没有定义类——或者任何其他东西——Visual C++ 2010 已经为包含一些类做好了准备。你可以使用 Visual C++ 2010 为我们的 CBox 类及其相关文件创建骨架。在类视图中右键单击 Ex8_11，从弹出的菜单中选择“添加类...”。然后你可以在显示的“添加类”对话框的左窗格中选择 C++ 类别，右窗格中选择 C++ 类模板，并按 Enter。然后你将能够在“通用 C++ 类向导”对话框中输入要创建的类名 CBox，如图 8-9 所示。

