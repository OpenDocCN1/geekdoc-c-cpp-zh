

5. 将下一行显示为粗体的构造函数添加到 Complex 类中。此构造函数接受两个 int 参数，并使用它们来填充 Real 和 Imaginary 属性。

```
class Complex
{
    ...
    public Complex(int real, int imaginary)
    {
        this.Real = real;
        this.Imaginary = imaginary;
    }
}
```

6. 以粗体显示的方式重写 ToString 方法。此方法返回表示复数的字符串，形式为 (x + yi)。

```
class Complex
{
    ...
    public override string ToString()
    {
        return String.Format("({0} + {1}i)", this.Real, this.Imaginary);
    }
}
```

7. 将重载的 + 运算符（以粗体显示）添加到 Complex 类中。这是二元加法运算符。它接受两个 Complex 对象，并通过执行练习开头表格中显示的计算将它们相加。该运算符返回一个包含此计算结果的新 Complex 对象。

```
class Complex
{
    ...
    public static Complex operator +(Complex lhs, Complex rhs)
    {
        return new Complex(lhs.Real + rhs.Real, lhs.Imaginary + rhs.Imaginary);
    }
}
```

8. 将重载的 – 运算符添加到 Complex 类中。此运算符遵循与重载的 + 运算符相同的形式。

```
class Complex
{
    ...
    public static Complex operator -(Complex lhs, Complex rhs)
    {
        return new Complex(lhs.Real - rhs.Real, lhs.Imaginary - rhs.Imaginary);
    }
}
```

9. 实现 * 运算符和 / 运算符。这两个运算符遵循与前两个运算符相同的形式，尽管计算稍微复杂一些。

（/ 运算符的计算已分解为两个步骤，以避免代码行过长。）

```
class Complex
{
    ...
    public static Complex operator *(Complex lhs, Complex rhs)
    {
        return new Complex(lhs.Real * rhs.Real - lhs.Imaginary * rhs.Real,
                           lhs.Imaginary * rhs.Imaginary + lhs.Real * rhs.Imaginary);
    }

    public static Complex operator /(Complex lhs, Complex rhs)
    {
        int realElement = (lhs.Real * rhs.Real + lhs.Imaginary * rhs.Imaginary) /
                          (rhs.Real * rhs.Real + rhs.Imaginary * rhs.Imaginary);
        int imaginaryElement = (lhs.Imaginary * rhs.Real - lhs.Real * rhs.Imaginary) /
                               (rhs.Real * rhs.Real + rhs.Imaginary * rhs.Imaginary);
        return new Complex(realElement, imaginaryElement);
    }
}
```

- 10. 在“代码和文本编辑器”窗口中显示 Program.cs 文件。将以下以粗体显示的语句添加到 Program 类的 DoWork 方法中：

```
static void DoWork()
{
    Complex first = new Complex(10, 4);
    Complex second = new Complex(5, 2);

    Console.WriteLine("First is {0}", first);
    Console.WriteLine("second is {0}", second);

    Complex temp = first + second;
    Console.WriteLine("Add: result is {0}", temp);

    temp = first - second;
    Console.WriteLine("Subtract: result is {0}", temp);

    temp = first * second;
    Console.WriteLine("Multiply: result is {0}", temp);

    temp = first / second;
    Console.WriteLine("Divide: result is {0}", temp);
}
```

此代码创建两个表示复数值 (10 + 4i) 和 (5 + 2i) 的 Complex 对象。代码会显示它们，然后测试您刚刚定义的每个运算符，并在每种情况下显示结果。

- 11. 在“调试”菜单上，单击“启动但不调试”。

验证应用程序是否显示以下图像中所示的结果。

![](img/d9ef2aad03011fc9c19e1bfdac39751d_461_0.png)

- 12. 关闭应用程序，并返回到 Visual Studio 2010 编程环境。

您现在已创建一个建模复数并支持基本算术运算的类型。在下一个练习中，您将扩展 Complex 类并提供相等运算符 == 和 !=。请记住，如果实现这些运算符，还应重写类从 Object 类型继承的 Equals 和 GetHashCode 方法。

## 实现相等运算符

- 1. 在 Visual Studio 2010 中，在“代码和文本编辑器”窗口中显示 Complex.cs 文件。

- 2. 将 == 和 != 运算符（以粗体显示）添加到 Complex 类中。请注意，这些运算符都使用 Equals 方法。Equals 方法将类的一个实例与作为参数指定的另一个实例进行比较。如果它们相等，则返回 true，否则返回 false。

```
class Complex
{
    ...
    public static bool operator ==(Complex lhs, Complex rhs)
    {
        return lhs.Equals(rhs);
    }

    public static bool operator !=(Complex lhs, Complex rhs)
    {
        return !(lhs.Equals(rhs));
    }
}
```

- 3. 在“生成”菜单上，单击“重新生成解决方案”。

“错误列表”窗口显示以下警告消息：

> 'ComplexNumbers.Complex' defines operator == or operator != but does not override Object.GetHashCode()
> 'ComplexNumbers.Complex' defines operator == or operator != but does not override Object.Equals(object o)

如果定义了 != 和 == 运算符，还应重写从 System.Object 继承的 Equals 和 GetHashCode 方法。

注意 如果未显示“错误列表”窗口，请在“视图”菜单上单击“错误列表”。

- 4. 在 Complex 类中重写 Equals 方法（如下一行以粗体显示）：

```
class Complex
{
    ...
    public override bool Equals(Object obj)
    {
        if (obj is Complex)
        {
            Complex compare = (Complex)obj;
            return (this.Real == compare.Real) &&
                   (this.Imaginary == compare.Imaginary);
        }
        else
        {
            return false;
        }
    }
}
```

Equals 方法接受一个 Object 作为参数。此代码验证参数的类型是否实际为 Complex 对象。如果是，此代码会比较当前实例和传入参数中的 Real 和 Imaginary 属性的值。如果相同，则该方法返回 true，否则返回 false。如果传入的参数不是 Complex 对象，则该方法返回 false。

重要 很想这样编写 Equals 方法：

```
public override bool Equals(Object obj)
{
    Complex compare = obj as Complex;
    if (compare != null)
    {
        return (this.Real == compare.Real) &&
               (this.Imaginary == compare.Imaginary);
    }
    else
    {
        return false;
    }
}
```

但是，表达式 compare != null 会调用 Complex 类的 != 运算符，该运算符会再次调用 Equals 方法，从而导致无限递归循环。

- 5. 重写 GetHashCode 方法。此实现仅调用从 Object 类继承的方法，但如果您愿意，可以提供自己的机制来为对象生成哈希代码。

```
class Complex
{
    ...
    public override int GetHashCode()
    {
        return base.GetHashCode();
    }
}
```

- 6. 在“生成”菜单上，单击“重新生成解决方案”。

验证解决方案现在生成时不报告任何警告。

- 7. 在“代码和文本编辑器”窗口中显示 Program.cs 文件。将以下代码添加到 DoWork 方法的末尾：

```
static void DoWork()
{
    ...
    if (temp == first)
    {
        Console.WriteLine("Comparison: temp == first");
    }
    else
    {
        Console.WriteLine("Comparison: temp != first");
    }

    if (temp == temp)
    {
        Console.WriteLine("Comparison: temp == temp");
    }
    else
    {
        Console.WriteLine("Comparison: temp != temp");
    }
}
```

> 注意 表达式 temp == temp 会生成一条警告消息“对同一变量进行比较；是否想比较其他内容？”在这种情况下，您可以忽略该警告，因为此比较是故意的；它是为了验证 == 运算符是否按预期工作。

- 8. 在“调试”菜单上，单击“启动但不调试”。验证显示的最后两条消息是这些：

```
Comparison: temp == first
Comparison: temp == temp
```

- 9. 关闭应用程序，并返回到 Visual Studio 2010。

