

## 12.2.2 Non-static member functions [class.mfct.non-static]

1 非静态成员函数可以针对其类类型的对象，或针对从其类类型派生（第13章）的类的对象，使用类成员访问语法（8.2.5, 16.3.1.1）进行调用。非静态成员函数也可以直接使用函数调用语法（8.2.2, 16.3.1.1），从其类或从其类派生的类的成员函数体内进行调用。

2 如果类 X 的非静态成员函数针对不是类型 X 或从 X 派生的类型的对象进行调用，则行为未定义。

3 当在类 X 的成员中使用一个 id-expression（8.1），且该 id-expression 不是类成员访问语法（8.2.5）的一部分，也不用于形成指向成员的指针（8.3.1），并且在可以使用 this 的上下文中（8.1.2），如果名称查找（6.4）将 id-expression 中的名称解析为某个类 C 的非静态非类型成员，并且 id-expression 可能被求值或 C 是或是 X 的基类，则 id-expression 将转换为类成员访问表达式（8.2.5），使用 (*this)（12.2.1）作为 . 运算符左侧的后缀表达式。[注：如果 C 不是 X 或 X 的基类，则类成员访问表达式格式不正确。——注结束] 同样，在名称查找期间，当用于类 X 成员函数定义中的 unqualified-id（8.1）解析为类 X 或其基类的静态成员、枚举值或嵌套类型时，该 unqualified-id 将转换为 qualified-id（8.1），其中 nested-name-specifier 指定成员函数的类。[示例：

```
struct tnode {
    char tword[20];
    int count;
    tnode* left;
    tnode* right;
    void set(const char*, tnode* l, tnode* r);
};
```

```cpp
void tnode::set(char* w, tnode* l, tnode* r) {
    count = strlen(w)+1;
    if (sizeof(tword) < count)
        perror("tnode string too long");
    strcpy(tword,w);
    left = l;
    right = r;
}
```

```cpp
void f(tnode n1, tnode n2) {
    n1.set("abc",&n2,0);
    n2.set("def",0,0);
}
```

在成员函数 tnode::set 的函数体中，成员名 tword、count、left 和 right 指的是调用该函数的对象的成员。因此，在调用 n1.set("abc",&n2,0) 中，tword 指的是 n1.tword，而在调用 n2.set("def",0,0) 中，它指的是 n2.tword。函数 strlen、perror 和 strcpy 不是类 tnode 的成员，应在其他地方声明。110) ——示例结束]

4 非静态成员函数可以声明为 const、volatile 或 const volatile。这些 cv 限定符会影响 this 指针的类型（12.2.2.1）。它们还会影响成员函数的函数类型（11.3.5）；声明为 const 的成员函数是 const 成员函数，声明为 volatile 的成员函数是 volatile 成员函数，声明为 const volatile 的成员函数是 const volatile 成员函数。[示例：

```cpp
struct X {
  void g() const;
  void h() const volatile;
};
```

X::g 是 const 成员函数，X::h 是 const volatile 成员函数。——示例结束]

5 非静态成员函数可以声明带有 ref-限定符（11.3.5）；参见 16.3.1。

6 非静态成员函数可以声明为 virtual（13.3）或 pure virtual（13.4）。

### 12.2.2.1 The this pointer [class.this]

1 在非静态（12.2.1）成员函数的函数体中，关键字 this 是一个 prvalue 表达式，其值为调用该函数的对象的地址。类 X 的成员函数中 this 的类型为 X*。如果成员函数声明为 const，则 this 的类型为 const X*；如果声明为 volatile，则 this 的类型为 volatile X*；如果声明为 const volatile，则 this 的类型为 const volatile X*。[注：因此，在 const 成员函数中，调用该函数的对象是通过 const 访问路径访问的。——注结束] [示例：

```cpp
struct s {
  int a;
  int f() const;
  int g() { return a++; } // error
  int h() const { return a++; } // error
};
int s::f() const { return a; }
```

s::h 函数体中的 a++ 格式不正确，因为它试图修改（部分）调用 s::h() 的对象。在 const 成员函数中不允许这样做，因为 this 是指向 const 的指针；也就是说，*this 具有 const 类型。——示例结束]

2 同样，在 volatile 成员函数中访问对象及其非静态数据成员时，适用 volatile 语义（10.1.7.1）。

3 cv 限定的成员函数只能在对象表达式（8.2.5）的 cv 限定程度与成员函数相同或较低时才能调用。[示例：

```cpp
void k(sk x, const sk y) {
  x.f();
  x.g();
  y.f();
  y.g(); // error
}
```

调用 y.g() 格式不正确，因为 y 是 const 而 s::g() 是非 const 成员函数，也就是说，s::g() 的限定程度低于对象表达式 y。——示例结束]

4 构造函数（15.1）和析构函数（15.4）不得声明为 const、volatile 或 const volatile。[注：但是，这些函数可以被调用以创建和销毁具有 cv 限定类型的对象，参见 15.1 和 15.4。——注结束]

## 12.2.3 Static members [class.static]

1 类 X 的静态成员 s 可以使用 qualified-id 表达式 X::s 引用；引用静态成员不必使用类成员访问语法（8.2.5）。静态成员可以使用类成员访问语法引用，在这种情况下，会对对象表达式求值。[示例：

```cpp
struct process {
  static void reschedule();
};
```

```cpp
});
process& g();
void f() {
    process::reschedule(); // OK: no object necessary
    g().reschedule(); // g() is called
}
```

——示例结束]

2 静态成员可以在其类的作用域或从其类派生（第13章）的类的作用域中直接引用；在这种情况下，静态成员的引用仿佛使用了 qualified-id 表达式，其中 qualified-id 的 nested-name-specifier 指定引用静态成员的类作用域。[示例：

```
int g();
struct X {
    static int g();
};
struct Y : X {
    static int i;
};
int Y::i = g(); // equivalent to Y::g();
```

——示例结束]

3 如果在静态成员定义中（紧跟在成员的 declarator-id 之后）使用了 unqualified-id（8.1），并且名称查找（6.4.1）发现该 unqualified-id 指的是成员类（或其基类）的静态成员、枚举值或嵌套类型，则该 unqualified-id 将转换为 qualified-id 表达式，其中 nested-name-specifier 指定引用成员的类作用域。[注：有关非静态数据成员和非静态成员函数使用限制，参见 8.1。——注结束]

4 静态成员遵循通常的类成员访问规则（第14章）。在类成员声明中使用时，static 说明符只能用于出现在类定义的 member-specification 中的成员声明。[注：不能在出现在命名空间作用域中的成员声明中指定。——注结束]

## 12.2.3.1 Static member functions [class.static.mfct]

1 [注：12.2.1 中描述的规则适用于静态成员函数。——注结束]

2 [注：静态成员函数没有 this 指针（12.2.2.1）。——注结束] 静态成员函数不得为 virtual。不得存在同名且参数类型相同（16.1）的静态函数和非静态函数。静态成员函数不得声明为 const、volatile 或 const volatile。

## 12.2.3.2 Static data members [class.static.data]

1 静态数据成员不是类的子对象的一部分。如果静态数据成员声明为 thread_local，则每个线程有一个该成员的副本。如果静态数据成员未声明为 thread_local，则该数据成员只有一个副本，由类的所有对象共享。

2 在类定义中声明的非内联静态数据成员不是定义，其类型可以是除 cv void 以外的不完全类型。在类定义中未内联定义的静态数据成员的定义应出现在包含该成员类定义的命名空间作用域中。在命名空间作用域的定义中，静态数据成员的名称应使用 :: 运算符由其类名限定。静态数据成员定义中的初始化器表达式位于其类的作用域中（6.3.7）。[示例：

