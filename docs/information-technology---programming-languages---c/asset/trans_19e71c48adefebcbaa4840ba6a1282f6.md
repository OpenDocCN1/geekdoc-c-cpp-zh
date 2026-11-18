

};
struct D : B {
void operator delete(void*);
};

void f() {
B* bp = new D;
delete bp; // uses D::operator delete(void*)
}

这里，类 D 的非数组对象的存储由 D::operator delete() 释放，原因是虚析构函数。— 结束注释 [注：虚析构函数对 delete 表达式的强制转换表达式引用类类型对象数组时实际调用的释放函数没有影响。例如，]

```
struct B {
virtual ~B();
void operator delete[](void*, std::size_t);
};

struct D : B {
void operator delete[](void*, std::size_t);
};

void f(int i) {
D* dp = new D[i];
delete [] dp; // uses D::operator delete[](void*, std::size_t)
B* bp = new D[i];
delete[] bp; // undefined behavior
}
```

— 结束注释

- 8 对释放函数的访问进行静态检查。因此，即使实际执行的可能是另一个函数，静态可见的释放函数也必须可访问。[示例：对于上面第 //(1) 行的调用，如果 B::operator delete() 是私有的，则 delete 表达式将格式错误。— 结束示例]

- 9 [注：如果释放函数没有显式异常规范，则视为指定了 noexcept(true)（15.4）。— 结束注]

## 12.6 初始化 [class.init]

- 1 当未为（可能带 cv 限定的）类类型（或其数组）的对象指定初始化器，或初始化器的形式为 () 时，对象按 8.5 中规定的方式进行初始化。

- 2 类类型（或其数组）的对象可以显式初始化；参见 12.6.1 和 12.6.2。

- 3 当类对象数组被初始化（无论是显式还是隐式）且元素由构造函数初始化时，构造函数应按照下标顺序为数组的每个元素调用；参见 8.3.4。[注：数组元素的析构函数按构造顺序的逆序调用。— 结束注]

### 12.6.1 显式初始化 [class.expl.init]

- 1 类类型的对象可以用带括号的 expression-list 进行初始化，其中 expression-list 构造为用于初始化对象的构造函数的参数列表。或者，可以使用 = 形式的初始化将单个 assignment-expression 指定为初始化器。适用直接初始化语义或复制初始化语义；参见 8.5。[示例：

```
struct complex {
    complex();
    complex(double);
    complex(double,double);
};

complex sqrt(complex,complex);

complex a(1);        // initialize by a call of
                     // complex(double)
complex b = a;       // initialize by a copy of a
complex c = complex(1,2); // construct complex(1,2)
                     // using complex(double,double)
                     // copy/move it into c
complex d = sqrt(b,c); // call sqrt(complex,complex)
                     // and copy/move the result into d
complex e;           // initialize by a call of
                     // complex()
complex f = 3;       // construct complex(3) using
                     // complex(double)
                     // copy/move it into f
complex g = { 1, 2 }; // construct complex(1, 2)
                     // using complex(double, double)
                     // copy/move it into g
```

> — 结束示例 [ 注：赋值运算符重载（13.5.3）对初始化没有影响。— 结束注 ]

- 2 类类型的对象也可以通过 braced-init-list 进行初始化。适用列表初始化语义；参见 8.5 和 8.5.4。[示例：

```
complex v[6] = { 1, complex(1,2), complex(), 2 };
```

这里，complex::complex(double) 用于初始化 v[0] 和 v[3]，complex::complex(double, double) 用于初始化 v[1]，complex::complex() 用于初始化 v[2]、v[4] 和 v[5]。另一个示例，

```
struct X {
    int i;
    float f;
    complex c;
} x = { 99, 88.8, 77.7 };
```

这里，x.i 用 99 初始化，x.f 用 88.8 初始化，并且 complex::complex(double) 用于初始化 x.c。— 结束示例 [ 注：对于任何聚合体，即使聚合体具有带用户定义类型转换的类类型成员，也可以在 initializer-list 中省略花括号；参见 8.5.1。— 结束注 ]

- 3 [ 注：如果 T 是没有默认构造函数的类类型，则未显式指定初始化器的任何 T 对象（或其数组）的声明均格式错误（参见 12.6 和 8.5）。— 结束注 ]

[ 注：具有静态或线程存储期的对象的初始化顺序在 3.6.2 和 6.7 中描述。— 结束注 ]

### 12.6.2 初始化基类和成员 [class.base.init]

- 1 在类的构造函数定义中，可以通过 ctor-initializer 为直接和虚基子对象以及非静态数据成员指定初始化器，其形式为

```
ctor-initializer:
    : mem-initializer-list
mem-initializer-list:
    mem-initializer ...opt
    mem-initializer , mem-initializer-list ...opt
mem-initializer:
    mem-initializer-id ( expression-listopt )
    mem-initializer-id braced-init-list
mem-initializer-id:
    class-or-decltype
    identifier
```

- 2 在 mem-initializer-id 中，未限定的标识符在构造函数所在类的作用域中查找，如果在该作用域中未找到，则在包含构造函数定义的作用域中查找。[ 注：如果构造函数所在类包含与类的直接或虚基类同名的成员，则由单个标识符组成的命名成员或基类的 mem-initializer-id 指向类成员。对于隐藏的基类，可以使用限定名称指定 mem-initializer-id。— 结束注 ] 除非 mem-initializer-id 命名构造函数所在类、构造函数所在类的非静态数据成员，或该类的直接或虚基类，否则 mem-initializer 格式错误。

- 3 mem-initializer-list 可以使用表示该基类类型的任何 class-or-decltype 来初始化基类。[示例：

```
struct A { A(); };
typedef A globalA;
struct B { };
struct C : public A, public B { C(); };
C::C() : globalA() {} // mem-initializer for base A
— 结束示例]
```

- 4 如果 mem-initializer-id 因为同时指定直接非虚基类和继承的虚基类而存在歧义，则 mem-initializer 格式错误。[示例：

```
struct A { A(); };
struct B : public virtual A { };
struct C : public A, public B { C(); };
C::C() : A() {} // ill-formed: which A?
— 结束示例]
```

- 5 ctor-initializer 可以初始化构造函数所在类的联合体成员。如果 ctor-initializer 为同一成员或同一基类指定了多个 mem-initializer，则 ctor-initializer 格式错误。

- 6 mem-initializer-list 可以使用表示构造函数所在类本身的任何 class-or-decltype 将构造函数委托给构造函数所在类的另一个构造函数。如果 mem-initializer-id 指定构造函数所在类，则它必须是唯一的 mem-initializer；该构造函数是委托构造函数，由 mem-initializer 选择的构造函数是目标构造函数。主构造函数是对象构造过程中首先调用的构造函数（即，不是该对象构造的目标构造函数）。目标构造函数通过重载决策选择。一旦目标构造函数返回，委托构造函数的函数体将被执行。如果构造函数直接或间接委托给自身，则程序格式错误；不需要诊断。[示例：

```
```cpp
struct C {
    C() { }            // #1: non-delegating constructor
    C(C): C(42) { }    // #2: delegates to #1
    C( char c ) : C(42.0) { } // #3: ill-formed due to recursion with #4
    C( double d ) : C('a') { } // #4: ill-formed due to recursion with #3
};
```
```

— 结束示例]

- 7 mem-initializer 中的 expression-list 或 braced-init-list 用于根据 8.5 中的直接初始化规则初始化指定的子对象（或者，在委托构造函数的情况下，初始化完整的类对象）。

[示例：

```
```cpp
struct B1 { B1(int); /* ... */ };
struct B2 { B2(int); /* ... */ };
struct D : B1, B2 {
    D(int);
    B1 b;
    const int c;
};
D::D(int a) : B2(a+1), B1(a+2), c(a+3), b(a+4)
    /* ... */ }
D d(10);
```
```

— 结束示例]

每个 mem-initializer 执行的初始化构成一个完整表达式。mem-initializer 中的任何表达式都作为执行初始化的完整表达式的一部分进行求值。当 mem-initializer-id 指示虚基类时，mem-initializer 在非最派生类的构造函数执行期间被忽略。

- 8 在非委托构造函数中，如果给定的非静态数据成员或基类未由 mem-initializer-id 指定（包括构造函数没有 ctor-initializer 因此没有 mem-initializer-list 的情况），且该实体不是抽象类（10.4）的虚基类，则

- — 如果该实体是带有 brace-or-equal-initializer 的非静态数据成员，则按 8.5 中规定的方式初始化该实体；
- — 否则，如果该实体是联合体成员（9.5），则不执行初始化；
- — 否则，该实体被默认初始化（8.5）。

[注：抽象类（10.4）永远不是最派生类，因此其构造函数永远不会初始化虚基类，因此相应的 mem-initializer 可以省略。— 结束注]

尝试初始化联合体的多个非静态数据成员会使程序格式错误。在类 X 的构造函数调用完成后，如果 X 的成员既未在构造函数体的复合语句执行期间被初始化，也未被赋值，则该成员具有不确定的值。

[示例：

```
```cpp
struct A {
    A();
};
```
```

