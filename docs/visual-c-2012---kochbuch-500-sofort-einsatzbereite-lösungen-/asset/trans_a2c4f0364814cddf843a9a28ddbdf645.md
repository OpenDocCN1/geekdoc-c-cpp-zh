

- 该示例并行化的是操作，而非数据！或者，你也可以使用 PLINQ 并行化 LINQ 查询，并让查询顺序执行。使用 PLINQ 也可以并行化数据。

- 在只有少数处理器内核的计算机上，产生的开销可能会对性能产生负面影响。

## R252 并行处理数组

通过 TPL 的 Parallel.For 方法，可以节省时间地组织循环语句。两个矩阵的乘法就是一个理想的示例，它在多个嵌套循环中执行。

为了充分体现 Parallel.For 方法的优势，我们将先以经典方式计算矩阵乘积，然后再与并行版本进行比较。对于时间测量，我们将使用 System.Diagnostics.Stopwatch 类。

虽然“矩阵乘法”并非本配方的重点，但我们仍不应忽略最基本的理论。

- 只有当第一个矩阵的列数等于第二个矩阵的行数时，两个矩阵 A 和 B 的乘积才有定义。
- 如果 A 是一个 n×m 矩阵，那么 B 必须是一个 m×k 矩阵。乘积矩阵 C = A × B 则是一个 n×k 矩阵。
- 要计算乘积矩阵的元素 cij，需将第一个矩阵的第 i 行与第二个矩阵的第 j 列相乘（标量积）。

### 界面

在 Windows 窗体应用程序的启动窗体上放置三个 GroupBox，每个 GroupBox 包含两个 TextBox。此外还有两个 Button 和多个 Label。对于六个 TextBox 中的三个，将 ReadOnly 设置为 True（参见结尾的运行时视图）。

### 源代码

```
using System.Diagnostics;
using System.Threading;
using System.Threading.Tasks;
...
public partial class Form1 : Form
{
    ...
}
```

一个辅助方法生成一个矩阵，并用 0 到 9 之间的随机数填充它：

```
private double[,] createMatrix(int rows, int cols)
{
    double[,] mtrx = new double[rows, cols];

    Random r = new Random();
    for (int i = 0; i < rows; i++)
    {
        for (int j = 0; j < cols; j++)
        {
            mtrx[i, j] = r.Next(10); // 0 ... 9
        }
    }
    return mtrx;
}
```

### 变体 1（普通顺序乘法）：

```
private double[,] MultSequential(double[,] A, double[,] B)
{
    int A_Rows = A.GetLength(0); // Zeilenzahl erste Matrix
    int A_Cols = A.GetLength(1); // Spaltenzahl " "
}
```

第二个矩阵的行数必须与第一个矩阵的列数相符，因此可以省略变量 B_Rows。

```
int B_Cols = B.GetLength(1);
```

声明一个空的结果数组：

```
double[,] C = new double[A_Rows, B_Cols];
```

三个嵌套循环：

```
for (int i = 0; i < A_Rows; i++) // für alle Zeilen von A
{
    for (int j = 0; j < B_Cols; j++) // ... alle Spalten von B
    {
        for (int k = 0; k < A_Cols; k++) // ... alle Spalten von A
        {
            C[i, j] += A[i, k] * B[k, j];
        }
    }
}
```

结果矩阵的一个元素是通过各个乘积的行和计算得出的：

```
C[i, j] += A[i, k] * B[k, j];
    }
}
return C;
}
```

### 变体 2（并行乘法）：

```
private double[,] MultParallel(double[,] A, double[,] B)
{
    int A_Rows = A.GetLength(0);
    int A_Cols = A.GetLength(1);
    int B_Cols = B.GetLength(1);
    double[,] C = new double[A_Rows, B_Cols];
}
```

仅并行化外层循环，从而按行对 A 进行分区。内层循环是一个以 i 作为传递参数的 Lambda 表达式：

```
Parallel.For(0, A_Rows, i =>
{
    for (int j = 0; j < B_Cols; j++)
    {
    }
});
```

使用临时变量而不是 C[i, j] 可以提高访问速度：

```
double tmp = 0;
for (int k = 0; k < A_Cols; k++)
{
    tmp += A[i, k] * B[k, j];
}
C[i, j] = tmp;
});
return C;
}
```

以下辅助例程用于接收输入参数以及时间测量，并使用一个简单的委托来缩短矩阵操作的代码：

```
private delegate double[,] MatrixOpIg(double[,] m1, double[,] m2);
```

将计算方法（MultSequential 或 MultParallel）的指针传递给测试例程：

```
private string loopTest(MatrixOpIg mMtr)
{
    int rowSA = Int32.Parse(textBox1.Text);
    int colSA = Int32.Parse(textBox2.Text);
    int colSB = Int32.Parse(textBox4.Text);
    textBox3.Text = textBox2.Text;
}
```

结果矩阵 C 具有 A 的行数和 B 的列数：

```
textBox5.Text = textBox1.Text;
textBox6.Text = textBox4.Text;
double[,] m1 = createMatrix(rowSA, colSA);
double[,] m2 = createMatrix(colSA, colSB);
```

```
Die Zeitmessung beginnt:
Stopwatch stpw = new Stopwatch();
stpw.Start();
Die Multiplikation wird ausgeführt (entweder Variante 1 oder Variante 2):
double[,] m3 = mMtr(m1, m2);
Die Zeitmessung stoppt:
stpw.Stop();
return stpw.ElapsedMilliseconds.ToString() + " Millisekunden";
}
Sequenzielle Schleife testen:
private void button1_Click(object sender, EventArgs e)
{
    label1.Text = loopTest(MultSequential);
}
Parallele Schleife testen:
private void button2_Click(object sender, EventArgs e)
{
    label2.Text = loopTest(MultParallel);
}
}
```

### 测试

你只需输入三个值，其余值会自动得出。

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_778_0.png)

根据两个矩阵的尺寸以及你 PC 的处理器内核数量，会得到不同的结果。矩阵越大，并行版本与顺序版本之间的性能差异就越明显。对于较小的矩阵，顺序版本更快，因为此时并行循环的开销会抵消并行处理的优势。

上图指的是一台拥有三个处理器内核的 PC。

### 备注

- 在我们的示例中，仅并行化外层循环，这通常是最大化并行性优势的最佳方式。

- 在我们的示例代码中，我们只使用了 For 方法的最简单重载，因为我们既不需要中止或中断迭代，也不需要保持线程的局部状态。该重载的第三个参数是 Action<int> 类型的委托。Action 委托始终返回 void。此处该委托是通过 Lambda 表达式创建的。如果你想对并行级别有更多控制，请使用 For 的众多重载之一。

- 上述委托使用一个单一的传递参数 i，其值对应当前迭代，并由运行时提供。起始值是当前线程正在处理的源段中第一个元素的索引。

- 所有线程处理完毕后，会返回一个 System.Threading.Tasks.ParallelLoopResult 对象，用于存储某些信息，例如最后一次迭代是否已完全执行。如果你想手动停止或中断循环，评估该对象可能很有用。不过，在我们的示例代码中，我们并未使用 For 的返回值。

- 如果在某个线程中发生异常，将引发 System.AggregateException。

## R253 带有两个项目的客户端/服务器应用程序

Visual Studio 支持基于组件的开发，其中一种方式是允许在解决方案内处理由多个组件（项目）组成的应用程序。

本配方通过一个由两个组件（客户端和服务器）组成的简单应用程序来演示这一点：

- ResServer 封装一个位图资源
- ResClient 显示此位图

同时还使用了集成在项目属性中的 Visual Studio 资源编辑器。

