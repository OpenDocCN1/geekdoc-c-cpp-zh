

## 19.9.3 函数调用运算符

函数调用运算符 operator() 可作为非静态成员函数进行重载。它常用于提供可调用接口、迭代器或多索引下标运算符。它比 operator[] 更灵活，因为它可以针对不同的签名进行重载。在示例 19.16 中，有一个用于 Matrix 类的多下标运算符。

### 示例 19.16 src/operators/matrix/matrix.h

```
[ . . . . ]
class Matrix {
public:
Matrix(int rows, int cols); 1
Matrix(const Matrix& mat); 2
~Matrix();
double& operator()(int i, int j);
double operator()(int i, int j) const;
// Some useful Matrix operations
Matrix operator+(const Matrix& mat); 3
Matrix operator-(const Matrix& mat) const; 4
Matrix operator*(const Matrix& mat) const; 5
bool operator==(const Matrix& mat) const;
int getRows() const;
int getCols() const;
QString toString() const;
private:
int mRows, mCols;
double **mNumArray;
//Some refactoring utility functions
void sweepClean(); 6
void clone(const Matrix& mat); 7
double rprod(int row, const Matrix& mat, int col) const;
/* Computes dot product of the host's row with mat's col. */
};
[ . . . . ]
```

- 1. 分配并清零所有单元格。
- 2. 拷贝构造函数；克隆 mat。
- 3. 删除主机内容；克隆 mat。
- 4. 矩阵加法。
- 5. 矩阵乘法。
- 6. 删除主机中的所有单元格。
- 7. 使用新内存创建主机的副本。

示例 19.17 实现了所需的两个多下标运算符版本——一个用于从 Matrix 获取值，另一个用于设置值。请注意，此实现使用了（未受保护的）数组下标，这是 C/C++ 数组的原生功能。这种用于正确处理底层数组的谨慎代码有助于为 Matrix 类提供安全可靠的公共接口，该接口使用（带范围检查的）函数调用下标。

### 示例 19.17 src/operators/matrix/matrix.cpp

```
[ . . . ]

double Matrix::operator()(int r, int c) const {
    assert(r >= 0 && r < m_Rows && c >= 0 && c < m_Cols);
    return m_NumArray[r][c];
}

double& Matrix::operator()(int r, int c) {
    assert(r >= 0 && r < m_Rows && c >= 0 && c < m_Cols);
    return m_NumArray[r][c];
}
```

示例 19.18 显示了构造函数的实现，它需要知道此 Matrix 需要多少行和多少列。

### 示例 19.18 src/operators/matrix/matrix.cpp

```
[ . . . ]

Matrix::Matrix(int rows, int cols): m_Rows(rows), m_Cols(cols) {
    m_NumArray = new double*[rows];
    for (int r = 0; r < rows; ++r) {
        m_NumArray[r] = new double[cols];
        for (int c = 0; c < cols; ++c)
            m_NumArray[r][c] = 0;
    }
}
```

构造函数为 Matrix 中每个单元格分配 double 值的空间，因此在示例 19.19 中实现的析构函数必须删除每个这样的单元格。我们将删除代码提取出来，以防需要实现其他成员函数。

### 示例 19.19 src/operators/matrix/matrix.cpp

```
[ . . . ]

void Matrix::sweepClean() {
    for (int r = 0; r < m_Rows; ++r)
        delete[] m_NumArray[r];
    delete[] m_NumArray;
}

Matrix::~Matrix() {
    sweepClean();
}
```

### 19.9.3.1 练习：函数调用运算符

完成 Matrix 类成员函数的实现，并编写客户端代码来彻底测试该类。

## 19.10 运行时类型识别

本节介绍 dynamic_cast 和 typeid 两个运算符，它们支持运行时类型识别（RTTI）。

将基类指针转换为派生类指针称为**向下转型**，因为从基类到派生类的转换被视为沿类层次结构向**下**移动。

在操作类型层次结构时，有时需要将指针下转型为更具体的类型。如果不进行下转型，则只能使用指针类型（基类）的接口。下转型的一种常见用例是在接受基类指针的函数内部。

RTTI 使程序员能够安全地将对象的指针和引用从基类转换为派生类类型。

dynamic_cast<D*>(ptr) 接受两个操作数：指针类型 D* 和多态类型 B* 的指针 ptr。如果 D 是 B 的基类（或 B 与 D 相同）

dynamic_cast<D*>(ptr) 是一个上转型（或根本不是转换），相当于 static_cast<D*>(ptr)。但如果 ptr 持有类型 D 对象的地址，其中 D 从 B 派生，则该运算符返回类型 D* 的下转型指针，指向同一个对象。如果转换不可能，则返回空指针。

dynamic_cast 执行运行时检查，以确定指针/引用转换是否有效。例如，假设你正在处理 QWidget* 集合。示例 19.20 显示了对 QWidget 集合的操作。进一步假设，你只想对按钮和旋转框进行操作，而让其他小部件保持不变。

### 示例 19.20 src/rtc/dynamic_cast.cpp

```
[ . . . ]
int processWidget(QWidget* wid) {
    if (wid->inherits("QAbstractSpinBox")) {
        QAbstractSpinBox* qasbp =
            static_cast<QAbstractSpinBox*>(wid);
        qasbp->setAlignment(Qt::AlignHCenter);
    }
    else {
        QAbstractButton* buttonPtr =
            dynamic_cast<QAbstractButton*>(wid);
        if (buttonPtr) {
            buttonPtr->click();
            qDebug() << QString("I clicked on the %1 button:")
                     .arg(buttonPtr->text());
        }
        return 1;
    }
    return 0;
}
[ . . . ]
QVector<QWidget*> widvec;
widvec.append(new QPushButton("OK"));
widvec.append(new QCheckBox("Checked"));
widvec.append(new QComboBox());
widvec.append(new QMenuBar());
widvec.append(new QCheckBox("With Fries"));
widvec.append(new QPushButton("Mooo!!!!"));
widvec.append(new QDateTimeEdit());
widvec.append(new QDoubleSpinBox());
```

```cpp
foreach (QWidget* widpointer, widvec) {
    processWidget(widpointer);
}
return 0;
}
```

- 1. 仅适用于由 moc 处理的 QObject。
- 2. 如果非空，则是有效的 QAbstractButton。

**注意**
qobject_cast（第 12.2 节）比 dynamic_cast 更快，但仅适用于 QObject 派生类型。

从运行时开销来看，dynamic_cast 的成本要高得多——可能是 static_cast 成本的 10 到 50 倍。然而，它们不是可互换的操作，并在不同情况下使用。

### 19.10.1 typeid 运算符

RTTI 中的另一个运算符是 typeid()，它返回关于其参数的类型信息。例如：

```cpp
void f(Person* pRef) {
    if(typeid(pRef) == typeid(Student)) {
        // pRef is actually a reference to a Student object.
        // Proceed with Student-specific processing.
    }
    else {
        // Nope! The object referred to by pRef is not a Student.
        // Proceed to do whatever alternative stuff is required.
    }
}
```

typeid() 返回与参数类型对应的 type_info 对象。

如果两个对象是相同类型，则它们的 type_info 对象应相等。typeid() 运算符可用于多态类型或非多态类型。它也可用于基本类型和自定义类。此外，typeid() 的参数可以是类型名或对象名。

以下是基于 g++ 4.4 的 `type_info` 类的一种可能实现：

```
class type_info {
private:
    type_info(const type_info&);
    // cannot be copied by users
    type_info& operator=(const type_info&);
    // implementation-dependent representation
protected:
    explicit type_info(const char *name);
public:
    virtual ~type_info();
    bool operator==(const type_info&) const;
    bool operator!=(const type_info&) const;
    bool before(const type_info& rhs) const;
    const char* name() const;
    // returns a pointer to the name of the type
};
// [...]
```

## 19.11 成员选择运算符

成员选择运算符有两种形式：

- `pointer->memberName`
- `object->memberName`

它们看起来相似，但存在重要区别：

- 第一个是二元运算符，第二个是一元运算符。
- 第一个是全局运算符且不可重载；第二个是可重载的成员函数。

当为类定义时，一元 `operator->()` 应返回指向具有名为 `memberName` 的成员的对象的指针。

实现 `operator->` 的对象通常称为**智能指针**。智能指针之所以得名，是因为它们可以被编程得比普通指针“更智能”。例如，`shared_ptr` 是一种智能指针，它维护指向 `QObject` 的引用计数指针。如果最后一个共享指针被删除，则会删除共享的 `QObject`。

