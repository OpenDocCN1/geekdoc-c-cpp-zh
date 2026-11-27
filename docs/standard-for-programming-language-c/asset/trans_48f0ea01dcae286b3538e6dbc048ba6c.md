

— 示例结束]

- (2.3) — 具有相同名称和相同参数类型列表（8.3.5）的成员函数声明，以及具有相同名称、相同参数类型列表和相同模板参数列表的成员函数模板声明，如果其中任何（但不是全部）具有 ref-qualifier（8.3.5），则不能重载：[示例：

```
class Y {
    void h() &;
    void h() const &;        // OK
    void h() &&;             // OK, all declarations have a ref-qualifier
    void i() &;              // ill-formed, prior declaration of i
    void i() const;          // has a ref-qualifier
};
— 示例结束]
```

3 [注意：如 8.3.5 所规定，具有等效参数声明的函数声明声明的是同一个函数，因此不能重载：

- (3.1) — 仅在使用等效 typedef“类型”方面不同的参数声明是等效的。typedef 不是单独的类型，而只是另一种类型的同义词（7.1.3）。[示例：

```
typedef int Int;
void f(int i);
void f(Int i);        // OK: redeclaration of f(int)
void f(int i) { /* ... */ }
void f(Int i) { /* ... */ }    // error: redefinition of f(int)
— 示例结束]
```

另一方面，枚举是不同的类型，可用于区分重载的函数声明。[示例：

```
enum E { a };
void f(int i) { /* ... */ }
void f(E i) { /* ... */ }
— 示例结束]
```

- (3.2) — 仅在指针 * 与数组 [] 方面不同的参数声明是等效的。也就是说，数组声明被调整为指针声明（8.3.5）。仅第二个及后续数组维度在参数类型中有意义（8.3.4）。[示例：

```
int f(char*);
int f(char[]);        // same as f(char*);
int f(char[7]);       // same as f(char*);
int f(char[9]);       // same as f(char*);

int g(char(*)[10]);
int g(char[5][10]);   // same as g(char(*)[10]);
int g(char[7][10]);   // same as g(char(*)[10]);
int g(char(*)[20]);   // different from g(char(*)[10]);
— 示例结束]
```

- (3.3) — 仅在一个是函数类型而另一个是同一函数类型的指针方面不同的参数声明是等效的。也就是说，函数类型被调整为指向函数类型的指针（8.3.5）。[示例：

```
void h(int());
void h(int (*)()); // redefinition of h(int())
void h(int x()) { } // definition of h(int())
void h(int (*x)()) { } // ill-formed: redefinition of h(int())
— 示例结束]
```

- (3.4) — 仅在 const 和/或 volatile 的存在或缺失方面不同的参数声明是等效的。也就是说，在确定正在声明、定义或调用哪个函数时，每个参数类型的 const 和 volatile 类型说明符被忽略。[示例：

```
typedef const int cint;
int f (int);
int f (const int); // redeclaration of f(int)
int f (int) { /* ... */ } // definition of f(int)
int f (cint) { /* ... */ } // error: redefinition of f(int)
— 示例结束]
```

仅以这种方式忽略参数类型规范最外层的 const 和 volatile 类型说明符；参数类型规范内部埋藏的 const 和 volatile 类型说明符是有意义的，可用于区分重载的函数声明。123) 特别是，对于任何类型 T，“指向 T 的指针”、“指向 const T 的指针”和“指向 volatile T 的指针”被视为不同的参数类型，“引用 T”、“引用 const T”和“引用 volatile T”也是如此。

- (3.5) — 仅在默认参数方面不同的两个参数声明是等效的。[示例：考虑以下内容：

```
void f (int i, int j);
void f (int i, int j = 99); // OK: redeclaration of f(int, int)
void f (int i = 88, int j); // OK: redeclaration of f(int, int)
void f (); // OK: overloaded declaration of f
void prog () {
f (1, 2); // OK: call f(int, int)
f (1); // OK: call f(int, int)
f (); // Error: f(int, int) or f()?
}
— 示例结束]
— 注意结束]

## 13.2 声明匹配 [over.dcl]

1 如果两个同名函数声明位于同一作用域且具有等效参数声明（13.1），则它们引用同一个函数。派生类的函数成员与基类中同名函数成员不在同一作用域。[示例：

```
struct B {
int f(int);
};
struct D : B {
int f(const char*);
};
```

123) 当参数类型包含函数类型时，例如在参数类型是指向函数的指针的情况下，内部函数类型的参数类型规范最外层的 const 和 volatile 类型说明符也被忽略。

```
};
```

这里 D::f(const char*) 隐藏了 B::f(int)，而不是重载它。

```
void h(D* pd) {
  pd->f(1);           // error:
                      //   D::f(const char*) hides B::f(int)
  pd->B::f(1);        // OK
  pd->f("Ben");       // OK, calls D::f
}
```

[示例结束]

- 2 局部声明的函数与包含作用域中的函数不在同一作用域。[示例：

```
void f(const char*);
void g() {
  extern void f(int);
  f("aad");           // error: f(int) hides f(const char*)
                      //   so there is no f(const char*) in this scope
}
```

```
void caller () {
  extern void callee(int, int);
  {
    extern void callee(int);   // hides callee(int, int)
    callee(88, 99);            // error: only callee(int) in scope
  }
}
```

[示例结束]

- 3 重载成员函数的不同版本可以有不同的访问规则。[示例：

```
class buffer {
private:
  char* p;
  int size;
protected:
  buffer(int s, char* store) { size = s; p = store; }
public:
  buffer(int s) { p = new char[size = s]; }
};
```

[示例结束]

## 13.3 重载决议 [over.match]

1 重载决议是一种机制，用于在给定要作为调用参数的表达式列表和基于调用上下文可调用的候选函数集合时，选择最佳函数进行调用。最佳函数的选择标准是参数的数量、参数与候选函数的参数类型列表匹配的程度、（对于非静态成员函数）对象与隐式对象参数匹配的程度，以及候选函数的某些其他属性。[注意：重载决议选择的函数不一定适合上下文。其他限制，例如函数的可访问性，可能使其在调用上下文中使用不正确。— 注意结束]

2 重载决议在语言的七个不同上下文中选择要调用的函数：

- (2.1) — 在函数调用语法中调用指定名称的函数（13.3.1.1.1）；
- (2.2) — 在函数调用语法中对类对象调用函数调用运算符、指向函数的转换函数、指向指针的引用转换函数或指向函数的引用转换函数（13.3.1.1,2）；
- (2.3) — 调用表达式中引用的运算符（13.3.1.2）；
- (2.4) — 调用类对象的构造函数用于默认或直接初始化（8.6）（13.3.1.3）；
- (2.5) — 调用类对象的用户定义转换用于复制初始化（8.6）（13.3.1.4）；
- (2.6) — 调用转换函数，用于从类类型表达式初始化非类类型对象（13.3.1.5）；以及
- (2.7) — 调用转换函数，用于转换为 glvalue 或类 prvalue，引用（8.6.3）将直接绑定到该值（13.3.1.6）。

每个上下文以其自身独特的方式定义候选函数集合和参数列表。但是，一旦识别出候选函数和参数列表，选择最佳函数在所有情况下都是相同的：

- (2.8) — 首先，选择候选函数的一个子集（具有适当数量的参数并满足某些其他条件的函数）以形成可行函数集合（13.3.2）。
- (2.9) — 然后，根据将每个参数与每个可行函数的相应参数匹配所需的隐式转换序列（13.3.3.1）选择最佳可行函数。

3 如果存在最佳可行函数且唯一，则重载决议成功并将其作为结果生成。否则重载决议失败，调用不正确。当重载决议成功，且最佳可行函数在使用它的上下文中不可访问（第 11 章）时，程序不正确。

## 13.3.1.1 候选函数和参数列表 [over.match.funcs]

- 1 13.3.1 的子章节描述了在使用重载决议的七个上下文中提交给重载决议的候选函数集合和参数列表。这些子章节中定义的源转换和构造仅用于描述重载决议过程。实现不需要使用此类转换和构造。
- 2 候选函数集合可以包含成员函数和非成员函数，以针对相同的参数列表进行解析。为了使此异构集合中的参数列表和参数列表可比，成员函数被视为具有额外参数，称为隐式对象参数，它表示调用成员函数的对象。为了重载决议的目的，静态和非静态成员函数都有隐式对象参数，但构造函数没有。
- 3 同样，在适当的情况下，上下文可以构造包含隐含对象参数的参数列表，以表示要操作的对象。由于参数和参数在各自列表中的位置相关联，惯例是隐式对象参数（如果存在）始终是第一个参数，隐含对象参数（如果存在）始终是第一个参数。
- 4 对于非静态成员函数，隐式对象参数的类型是

- (4.1) — 对于未声明 ref-qualifier 或带 & ref-qualifier 的函数，“指向 cv X 的左值引用”
- (4.2) — 对于带 && ref-qualifier 声明的函数，“指向 cv X 的右值引用”

其中 X 是函数所属的类，cv 是成员函数声明上的 cv 限定。[示例：对于类 X 的 const 成员函数，额外参数被假定具有类型“指向 const X 的引用”。— 示例结束] 对于转换函数，为了定义隐式对象参数的类型，该函数被视为隐含对象参数所属类的成员。对于通过 using-声明引入到派生类的非转换函数，为了定义隐式对象参数的类型，该函数被视为派生类的成员。对于静态成员函数，隐式对象参数被视为匹配任何

