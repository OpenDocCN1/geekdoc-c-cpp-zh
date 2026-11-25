
template <class F> class NewtonRaphson

其中 F 是表示函数 f 的用户定义类，即 F 必须提供一个返回函数值的成员

```
Array<double,1> operator()( Array<double,1> x)
```

一个返回雅可比矩阵的成员

```
Array<double,2> Jacobian(Array<double,1> x)
```

以及成员函数

```
int argdim() // The dimension of the argument vector.
int redim() // The dimension of the result vector.
```

请注意，此模板不如前一节中的模板那么通用：该函数被明确假设以 Blitz++ double 数组作为参数并返回 Blitz++ double 数组。NewtonRaphson 构造函数

```
NewtonRaphson(F& xf,double xeps,
unsigned long xmaxit = 100000)
```

以函数对象、所需精度和算法的最大迭代次数作为其参数。一旦问题设置完成，调用 NewtonRaphson 的成员函数

```
Array<double,1> solve(Array<double,1>& x,
const Array<double,1>& x0)
```

如果找到解，则返回 (2.66) 的一个解。这里 x 是根搜索的起始点，y0 是目标函数值 y0。请注意，如果当前点 x 不再变化超过所需精度，或目标函数值在所需精度内达到，则算法终止。如果在搜索解的过程中超过最大迭代次数，NewtonRaphson 将抛出 std::runtime_error 异常。

如果显式实现函数 f 的雅可比矩阵过于繁琐，则仅通过 operator() 提供函数值的类可以使用 NewtonRaphson.hpp 中也提供的 NumericalJacobian 模板通过有限差分数值计算的雅可比矩阵进行“装饰”29。

29 这是“装饰器”面向对象设计模式的应用，该模式在 Gamma、Helm、Johnson 和 Vlissides (1995) 的开创性著作中有所描述，唯一的修改是附加功能不是在运行时动态添加，而是在编译时添加，因为出于效率原因我们使用模板而非继承。

文件 NewtonRaphson_example.cpp 为该模板以及 NumericalJacobian 模板提供了用法示例。请注意，当函数不单调时，(2.66) 可能有多个解。在这种情况下，找到哪个解取决于起始点。此模板还可用于，例如，将利率期限结构拟合到数据（见下文 2.6.3 节）。

## 2.5.3 Brent 线搜索与 Powell 最小化算法

许多金融问题涉及多维非线性优化。例如，将模型校准到市场数据可能通过最小化市场价格与模型价格之间的平方差之和来完成，其中模型价格是模型参数的非线性函数。本节介绍一种相对稳健的非线性优化算法，它特别易于使用，因为它不需要目标函数的导数。要解决的问题是

$$\min_x f(x)$$

其中

$$f : \mathbb{R}^d \to \mathbf{D}$$

是一个带有向量参数并在实数线上某个范围 D 内返回标量的函数。

该算法通过执行一系列一维最小化（线搜索）来构建，因此作为第一个构建块，我们需要一个例程，该例程沿着通过 \(\mathbb{R}^d\) 的特定方向 \(\Delta x\) 最小化 \(f(x)\)。如果我们在 \(\mathbb{R}^d\) 中的当前位置是 \(x_0\)，则此一维问题可以写成

$$\min_{\lambda \in \mathbb{R}} f(x_0 + \lambda \Delta x)$$

该问题可以使用 Brent 线搜索进行数值求解，该方法基于抛物插值。为了简化记号，设

$$g(\lambda) = f(x_0 + \lambda \Delta x)$$

假设我们在三个点 \(\lambda_1, \lambda_2, \lambda_3\) 处评估了 \(g(\cdot)\)。那么通过这些点的抛物线的最小值的横坐标 \(\lambda\) 由以下公式给出

$$\lambda = \lambda_2 - \frac{1}{2} \frac{(\lambda_2 - \lambda_1)^2(g(\lambda_2) - g(\lambda_3)) - (\lambda_2 - \lambda_3)^2(g(\lambda_2) - g(\lambda_1))}{(\lambda_2 - \lambda_1)(g(\lambda_2) - g(\lambda_3)) - (\lambda_2 - \lambda_3)(g(\lambda_2) - g(\lambda_1))}$$

除非三个点位于一条直线上，否则这总是为 \(\lambda\) 得到一个有效值。在这种情况下，代码必须做得健壮，如同通过三个点的抛物线有极大值而非极小值的情况一样。

假设已知求解 (2.78) 的 \(\lambda\) 位于区间 \((a, b)\) 中（因为，比如说，对于某个 \(c \in (a, b)\)，有 \(g(a) > g(c)\) 和 \(g(b) > g(c)\)）。其思路是，如果可能，首先使用 (2.80) 计算 \(\lambda\)。只有当 \(\lambda \in (a, b)\) 且，为了防止算法中出现非收敛循环，与前一个“最佳” \(\lambda\) 的变化小于上一步中 \(\lambda\) 对应变化的一半时，此 \(\lambda\) 才被接受为线搜索的下一步。如果抛物线 \(\lambda\) 根据这些标准不可接受，则通过简单的二分法找到一个新的 \(\lambda\)。这样，（希望）通过抛物插值实现快速收敛到最小值，而简单的二分法步骤则确保算法的稳健性。该算法在文件 Linesearch.hpp 中实现为

```
template <class F, class realtype>
class GeneralBrentLinesearch
```

30 请注意，给定一个求解最小化问题的算法，可以通过设置 \(f(x) = -g(x)\) 来最大化函数 \(g(x)\)。

在命名空间 quantfin::opt 中。类 F 表示函数 $f(x)$ 并必须提供一个

```
rettype operator()(Array <rettype, 1>& x)
```

其中 rettype 是返回值的类型以及函数参数 x 中每个元素的类型——通常，rettype 将被设置为 double。GeneralBrentLinesearch 提供一个

```
rettype operator()(F& f,
Array <rettype, 1>& curpos,
const Array <rettype, 1>& xdirection,
rettype eps,
unsigned long maxit);
```

其中 curpos 表示 (2.78) 中的起始点 $x_0$，xdirection 表示线搜索的方向 \(\Delta x\)，eps 表示识别最小值时的数值容差，maxit 表示搜索最小值时允许的最大迭代次数。

现在我们有了一个沿 \(\mathbf{R}^d\) 中任意方向最小化 \(f(x)\) 的线搜索算法，我们可以解决完整的多维最小化问题 (2.77)。同样，基本思想非常简单：沿着 \(\mathbf{R}^d\) 中的不同方向依次最小化 \(f(x)\)，重复该过程直到达到多维最小值。主要问题（也是区分不同求解方法的一点）是找到一个“良好”的方向选择。特别是，人们希望避免一种情况：沿一个方向进行最小化所取得的进展，在随后沿另一个方向进行的最小化中某种程度上丢失。形式上，这可以这样实现：如果算法沿方向 u 移动到一个最小值，那么在该点 \(f\) 的梯度 \(\nabla f\) 必然与 u 正交。如果在沿新方向 v 移动时保持这种正交性，那么沿 v 的任何新点仍将是沿方向 u 的一个最小值，沿 u 的最小化将不必重复。理想情况下，人们希望在所有后续线搜索方向上都保持此条件。显然，这只有在二阶偏导数的黑塞矩阵是常数时才可能，即函数 f(x) 可以写成二次型

```
$$f(x) = c - bx + \frac{1}{2}x^T A x \ , \quad b \in \mathbf{R}^d, A \in \mathbf{R}^{d \times d}$$
```

在这种情况下，\(\nabla f = A x - b\)，因此作为新方向 v，梯度 \(\nabla f\) 随 \(Av\) 变化，正交性条件变为 \(Av \perp u\)，即

```
$$u^T A v = 0$$
```

满足此条件的两个向量被称为共轭。给定一组 d 个线性无关的共轭方向，最小化算法将在 d 次线搜索后必然收敛。当然，在实践中，(2.83) 仅近似成立（在某点 \(x^{(0)}\) 附近对 f 进行泰勒展开的意义上），因此需要重复进行 d 次线搜索的集合。

Powell 方法是一种生成 d 个互为共轭方向的方法，使用
