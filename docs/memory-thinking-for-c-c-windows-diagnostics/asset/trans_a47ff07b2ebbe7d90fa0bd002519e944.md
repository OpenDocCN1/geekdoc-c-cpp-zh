

## 结构体拷贝构造函数

```
struct MyFunction
{
    MyFunction(): field(){} 
    MyFunction(int _field): field(_field) {} 
    MyFunction(const MyFunction& src): 
        field(src.field) { ++field; } 
    int field; 
    int operator()() { return field; } 
} myFunction; 

MyFunction myFunction2(myFunction); 
MyFunction myFunction3 = myFunction;
```

当我们拷贝对象但需要复杂的拷贝逻辑或非平凡的内存管理时，拷贝构造函数方法非常有用。如果我们不打算修改源对象，则将源对象引用作为 const 传递。

代码示例：

```
struct MyFunction
{
    MyFunction(): field(){} 
    MyFunction(int _field): field(_field) {} 
    MyFunction(const MyFunction& src): 
        field(src.field) { ++field; } 
    int field; 
    int operator()() { return field; } 
} myFunction; 

MyFunction myFunction2(myFunction); 
MyFunction myFunction3 = myFunction;
```

## 结构体拷贝赋值

```
struct MyFunction
{
    MyFunction(): field(){} 
    MyFunction(int _field): field(_field){}
    MyFunction(const MyFunction& src):
        field(src.field) { ++field; }
    MyFunction& operator=(const MyFunction& src)
    { if (this != &src) { field = src.field; }
      return *this; }
    int field;
    int operator()() { return field; }
} myFunction;

MyFunction myFunction2;
myFunction2 = myFunction;
```

在非平凡赋值的情况下，我们可以实现赋值运算符。但是，我们应当小心不要拷贝自身（this），并且返回指向自身的非 const 引用（*this）以允许链式拷贝。

```
struct MyFunction
{
    MyFunction(): field(){} 
    MyFunction(int _field): field(_field){}
    MyFunction(const MyFunction& src):
        field(src.field) { ++field; }
    MyFunction& operator=(const MyFunction& src)
    { if (this != &src) { field = src.field; }
      return *this; }
    int field;
    int operator()() { return field; }
} myFunction;

MyFunction myFunction2;
myFunction2 = myFunction;
```

## 结构体析构函数

```
struct MyFunction
{
    MyFunction(): field(){} 
    ~MyFunction() { /* close resources */ }
    MyFunction(int const field): field(field) {}
    MyFunction(const MyFunction& src):
        field(src.field) { ++field; }
    MyFunction& operator=(const MyFunction& src)
    {
        if (this != &src) { field = src.field; }
        return *this;
    }
    int field;
    int operator()() { return field; }
};
{ MyFunction myFunction; }
```

如果我们想要一些复杂的逻辑，例如在局部对象超出作用域或被删除时释放资源，该怎么办？析构函数是在这种情况下自动调用的方法。

```
struct MyFunction
{
    MyFunction(): field(){} 
    ~MyFunction() { /* close resources */ }
    MyFunction(int const field): field(field) {}
    MyFunction(const MyFunction& src):
        field(src.field) { ++field; }
    MyFunction& operator=(const MyFunction& src)
    {
        if (this != &src) { field = src.field; }
        return *this;
    }
    int field;
    int operator()() { return field; }
};
{
    MyFunction myFunction;
}
```

## 结构体析构函数层次结构

```
struct IFunction
{
    ~IFunction() { }
    virtual int operator()() = 0;
};

struct MyFunction : IFunction
{
    ~MyFunction() { /* close resources */ }
    int field;
    int operator()() override { return field; }
};

IFunction *pIFunction = new MyFunction;
pIFunction->operator()();
(*pIFunction)();
delete pIFunction; // ~IFunction()
```

从概念上讲，析构函数就像普通方法一样，因此当我们有一个指向派生类对象的基类指针时，可能会调用错误的析构函数。

```
struct IFunction
{
    ~IFunction() { }
    virtual int operator()() = 0;
};

struct MyFunction : IFunction
{
    ~MyFunction() { /* close resources */ }
    int field;
    int operator()() override { return field; }
};

IFunction *pIFunction = new MyFunction;
pIFunction->operator()();
(*pIFunction)();
delete pIFunction; // ~IFunction()
```

## 结构体虚析构函数

```
struct IFunction
{
    virtual ~IFunction() {}
    virtual int operator()() = 0;
};

struct MyFunction : IFunction
{
    ~MyFunction() override { /* close resources */ }
    int field;
    int operator()() override { return field; }
};

IFunction *pIFunction = new MyFunction;
pIFunction->operator()();
(*pIFunction)();
delete pIFunction; // ~MyFunction()
```

为了确保调用正确的析构函数，建议也将它们声明为虚函数：

```
struct IFunction
{
    virtual ~IFunction() {}
    virtual int operator()() = 0;
};

struct MyFunction : IFunction
{
    ~MyFunction() override { /* close resources */ }
    int field;
    int operator()() override { return field; }
};

IFunction *pIFunction = new MyFunction;
pIFunction->operator()();
(*pIFunction)();
delete pIFunction; // ~MyFunction()
```

![](img/3e403d4843226f5247dd4390b24d8e91_171_0.png)

由于析构函数也是一种方法，因此在不应使用标准 delete 方法的情况下，可以直接调用它，例如，当对象使用定位 new 分配时：

```
struct Resource
{
    Resource() { /* acquire */ }
    ~Resource() { /* release */ }

private:
    int m_hData;
};

char buf[sizeof(Resource)];
Resource *pResource = new(buf) Resource();
// ...
pResource->~Resource();
```

![](img/3e403d4843226f5247dd4390b24d8e91_172_0.png)

拷贝构造函数和拷贝赋值运算符的源类型相同。如果我们想要赋值不同的结构体类型，该怎么办？我们可以定义自定义转换运算符（也可以使用“转换”构造函数）：

```
struct A
{
    unsigned int u1;
    unsigned int u2;
};

struct B
{
    unsigned long long ull;
    operator A()
    {
        return A
        {
            (unsigned int)(ull & 0xFFFFFFFF),
            (unsigned int)(ull >> 32)
        };
    };
};

B b;
A a = b;
```

## 按值传递参数

- 原始值不变
- 低效/高效（基本类型）
- 对象切割（将派生类作为基类传递）
- 拷贝构造函数/析构函数

```
void func(MyStruct ms) {
  ms.field = 0;
}
func(myStruct);

void func(int i) {
  i = 0;
}
func(1);
```

当我们按值传递参数时，函数内部的任何修改在返回后都会丢失。按值传递基本类型是高效的，但传递结构体则不然，除非它们非常简单：可能会调用各种函数，例如拷贝构造函数和析构函数，除非编译器进行了优化。使用继承时，也存在对象切割的可能性。

代码示例：

```
void func(MyStruct ms) {
  ms.field = 0;
}
func(myStruct);

void func(int i) {
  i = 0;
}
func(1);
```

## 按指针/引用传递参数

- 原始值可能会改变
- 高效/低效（基本类型）
- 指针/引用按值传递
- 指针的指针（按指针传递）

```
void func(MyStruct *pms)
{
    pms->field = 0;
}
func(&myStruct);

void func(int& ri)
{
    ri = 0;
}
int i{0};
func(i);
```

如果我们希望结构体高效，同时又要保留对原始值的修改，则需要按引用传递。同样，这对于基本类型可能是低效的。

代码示例：

| void func(MyStruct *pms) | void func(int& ri) |
|---|---|
| { pms->field = 0; } | { ri = 0; } |
| func(&myStruct); | int i{0}; |
| | func(i); |

## 按指针/引用传递常量参数

- 原始值不变
- 高效/低效（基本类型）
- 指针/引用按值传递
- 可以传递临时值

```
void func(const MyStruct *pms)
{
    pms->field = 0;
}
func(&myStruct);

void func(const int &ri)
{
    ri = 0;
}
func(int(0));
```

如果我们只希望结构体高效，则需要按常量引用传递。在这种情况下，我们也无法修改原始值。

代码示例：

```
void func(const MyStruct *pms)
{
    pms->field = 0;
}
func(&myStruct);

void func(const int &ri)
{
    ri = 0;
}
func(int(0));
