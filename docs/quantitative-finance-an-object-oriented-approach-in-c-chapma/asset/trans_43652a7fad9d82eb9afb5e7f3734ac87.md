
```
class Matrix {
protected:
    int r; //< number of rows
    int c; //< number of columns
    double d; //< array of doubles for matrix contents
public:
    Matrix(int nrows,int ncols,double ini = 0.0);
    Matrix();
    inline double operator()(int i,int j) const;
    inline double& operator()(int i,int j);
    friend Matrix operator+(const Matrix &A,const Matrix &B);
    friend Matrix operator*(const Matrix &A,double x);
    /* ... */
};
```

清单 1.7: 带有受保护数据成员的 Matrix 类定义

operator+(const Matrix &A, const Matrix &B) (1.28)

请注意，在此情况下 A + B 将返回一个 Matrix，而非 SquareMatrix，因此可能希望还重载 operator + 为

SquareMatrix operator+(const SquareMatrix &A, const SquareMatrix &B); (1.29)

SquareMatrix 与 Matrix 之间的继承关系使用以下语法定义：

class SquareMatrix : public Matrix { (1.30)

其中关键字 public 表示 Matrix 中声明为 public 的所有成员也将是 SquareMatrix 的 public 成员 14

鉴于 Listing 1.5 中 Matrix 类的定义方式，SquareMatrix 的成员函数无法访问 Matrix 的数据成员——它们是私有的。因此，SquareMatrix::determinant() 需要使用公共的 Matrix::operator()() 来访问矩阵元素。如果这不是我们想要的，即如果我们希望在不将这些成员设为公共的情况下授予派生类对某些成员的访问权限，则可以将其声明为 protected。因此，用清单 1.7 中给出的定义替换之前的 Matrix 定义，将允许 SquareMatrix::determinant() 访问 Matrix 的数据成员。然而，这未必是个好主意，因为这意味着对 Matrix 内部表示的任何更改都可能影响所有派生类。

最后，请注意，在 (1.26) 中，为 SquareMatrix 声明了一个构造函数，尽管该类定义本身没有数据成员。15 在这里，构造函数的唯一目的是使用以下语法调用基类的构造函数：

```
SquareMatrix::SquareMatrix(int nrows)
: Matrix(nrows, nrows) { }
```

### 1.3.3 多态性

假设现在我们想向库中添加一个表示对角矩阵的类。对角矩阵是方阵，因此一种可能性是从 SquareMatrix 派生一个 DiagonalMatrix 类。然而，鉴于当前的矩阵类定义，这样做既不高效，也不安全。之所以不高效，是因为 Matrix 为矩阵的所有元素分配内存，包括非对角元素，而在对角矩阵中这些元素已知为零。之所以不安全，是因为用户可以使用重载的 operator () 将 DiagonalMatrix 的非对角元素改为非零值。本质上，我们希望 DiagonalMatrix 从其父类继承接口（即公共成员函数的声明），同时能够重写此功能的实现。天真地，有人可能通过定义以下内容来实现这一点：

```
class DiagonalMatrix : public SquareMatrix {
public:
DiagonalMatrix(int nrows);
double& operator()(int i, int j);
double operator()(int i, int j) const;
};
```

将 operator()(int i, int j) 声明为 DiagonalMatrix 的成员，将允许我们以特定于 DiagonalMatrix 的方式实现此运算符——它将“隐藏”基类中定义的 Matrix::operator()。然而，请考虑以下程序语句：

```
DiagonalMatrix D(n);
Matrix& M = D;
M(1,2) = 1.3;
```

这是合法的 C++ 代码，因为 DiagonalMatrix “是一个” Matrix（即 Matrix 是 DiagonalMatrix 的基类）。然而，最后一条语句将调用 Matrix::operator()，而非 DiagonalMatrix::operator()，可能导致意外后果。可以通过将派生类可能重写的任何成员函数声明为 virtual 来避免此问题。如果 Matrix 的定义如下：

![](img/a42cb4a0b97f32a3e3e0c3f2e94e4795_40_0.png)

```
class Matrix {
/* ... */
virtual double& operator()(int i, int j);
virtual double operator()(int i, int j) const;
/* ... */
};
```

并且在 (1.32) 中，(1.33) 中的最后一条语句将按预期调用 DiagonalMatrix::operator()()。这就是多态性：基类定义接口，即使我们通过基类引用派生类实例，也会调用派生类实例的正确成员函数。这样做的优点是，我们现在可以编写仅依赖于基类公共成员函数正确实现的代码——该代码将无需修改即可在所有从基类派生的类上工作。

尚待解决的问题是，如果 DiagonalMatrix 将其填充为大部分零值，则 Matrix 的内部表示相当浪费——即，人们可能希望派生类具有不同于其基类的内部表示。解决此问题的方法是将 Matrix 定义为抽象基类，如清单 1.8 所示。Matrix 的类定义列出了表示对任意矩阵进行操作的成员函数。这些函数在此抽象级别未实现，它们是纯虚函数，通过在成员函数/运算符声明中添加 = 0 来指示。带有纯虚函数的类是抽象类；它们不能被实例化——只有实现了基类中定义的所有纯虚函数的具体派生类才能被实例化。矩阵内部表示的实际实现被推迟到更具体的派生类。请考虑图 1.1 中的类层次结构。我们现在将 SquareMatrix 定义为

```
class Matrix {
public:
    virtual ~Matrix();
    virtual double operator()(int i, int j) const = 0;
    virtual double& operator()(int i, int j) = 0;
    virtual Matrix transpose() = 0;
    /* ... ... */
};
```

清单 1.8: 作为抽象基类的 Matrix

```
class SquareMatrix : public Matrix {
public:
    double determinant() const;
};
```

它仅提供一个额外的成员函数 `determinant()`，但不实现其父类中声明的纯虚函数；因此 `SquareMatrix` 也是一个抽象类。请注意，`determinant()` 不需要是虚函数，因为它可以通过运算符 `()` 访问矩阵元素来实现，该运算符将由具体派生类提供。16 `DenseMatrix` 是一个具体类，其实现基本与我们最初的 `Matrix` 实现相同。可以使用多重继承来创建具体类 `DenseSquareMatrix`，而 `DiagonalMatrix` 是一个具有不同内部表示的具体类。请注意，由于我们现在有不同的矩阵内部表示，其内存必须在构造函数中分配并在析构函数中释放，因此析构函数也必须声明为虚函数，以确保为派生类调用正确的析构函数。

## 1.4 模板

假设现在我们希望实现一组矩阵类，其中矩阵的内容是 `double` 以外的某种类型，例如 `complex` 类型，其中 `complex` 是一个用于表示复数的类。如果所有必需的运算符都已重载为能够正确处理 `complex` 类型的参数，那么如图 1.1 所示的复数矩阵类层次结构实现与 `double` 矩阵的实现相同，唯一的区别是所有声明中的类型 `complex` 替换了 `double`。然而，通过从我们的 `double` 矩阵实现复制粘贴来实现复数矩阵既耗时、不优雅又容易出错。幸运的是，C++ 提供了一种语言设施，即 `templates`，即接受一个或多个类型作为参数的元类和元函数。例如，将 `Matrix` 实现为模板而不是
