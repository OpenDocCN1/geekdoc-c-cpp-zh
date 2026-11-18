

```
B* pb = new (p) D1;
pb->mutate();
&pb; // OK: pb points to valid memory
void* q = pb; // OK: pb points to valid memory
pb->~D1(); // undefined behavior, lifetime of *pb has ended
}
```
— end example]

6 同样，在对象的生命周期开始之前但对象将占用的存储已被分配之后，或者在对象的生命周期结束但对象所占用的存储被重用或释放之前，任何指向原始对象的 glvalue 都可以使用，但仅限于有限的方式。对于构造或销毁中的对象，参见 12.7。否则，这样的 glvalue 引用已分配的存储（3.7.4.2），并且使用不依赖于其值的 glvalue 属性是 well-defined 的。如果出现以下情况，程序具有未定义行为：

- 对这样的 glvalue 应用左值到右值转换（4.1），
- 该 glvalue 用于访问对象的非静态数据成员或调用对象的非静态成员函数，或
- 该 glvalue 隐式转换（4.10）为基类类型的引用，或
- 该 glvalue 用作 static_cast（5.2.9）的操作数，除非转换最终为 cv char& 或 cv unsigned char&，或
- 该 glvalue 用作 dynamic_cast（5.2.7）的操作数或作为 typeid 的操作数。

7 如果，在对象的生命周期结束但对象所占用的存储被重用或释放之前，在原始对象所占用的存储位置创建了一个新对象，那么指向原始对象的指针、引用原始对象的引用或原始对象的名称将自动引用新对象，并且一旦新对象的生命周期开始，就可以用来操作新对象，前提是：

- 新对象的存储恰好覆盖原始对象所占用的存储位置，且
- 新对象与原始对象具有相同的类型（忽略顶层 cv 限定符），且
- 原始对象的类型不是 const 限定的，并且如果是类类型，则不包含任何类型为 const 限定或引用类型的非静态数据成员，且
- 原始对象是类型 T 的最派生对象（1.8），且新对象是类型 T 的最派生对象（即，它们不是基类子对象）。[ 示例:

```
struct C {
int i;
void f();
const C& operator=( const C& );
};

const C& C::operator=( const C& other ) {
if ( this == &other ) {
this->~C(); // lifetime of *this ends
new (this) C(other); // new object of type C created
f(); // well-defined
}
return *this;
}
```

— 示例结束]

## § 3.8

```
}
C c1;
C c2;
c1 = c2; // well-defined
c1.f(); // well-defined; c1 refers to a new object of type C
```
— 示例结束 ]

- 8 如果程序结束了具有静态（3.7.1）、线程（3.7.2）或自动（3.7.3）存储期的类型 T 对象的生命周期，并且 T 具有非平凡析构函数，39) 则程序必须确保在隐式析构函数调用发生时，原始类型的对象占据同一存储位置；否则程序的行为是未定义的。即使块是通过异常退出的，这也是成立的。[ 示例:

```
class T { };
struct B {
  B();
  ~B();
};
void h() {
  B b;
  new (&b) T; // undefined behavior at block exit
}

[ 示例结束 ]
```

- 9 在具有静态、线程或自动存储期的 const 对象所占用的存储位置创建新对象，或者在这样的 const 对象在其生命周期结束前曾占用的存储位置创建新对象，会导致未定义行为。[ 示例:

```
struct B {
  B();
  ~B();
};
const B b;
void h() {
  b.~B();
  new (const_cast<B*>(&b)) const B; // undefined behavior
}

[ 示例结束 ]
```

- 10 在本节中，“before”和“after”指的是“happens before”关系（1.10）。[ 注: 因此，如果在一个线程中构造中的对象在没有足够同步的情况下从另一个线程引用，则会导致未定义行为。— 注结束 ]

## 3.9 类型 [basic.types]

- 1 [ 注: 3.9 及其子章节对实现关于值的表示提出了要求。有两种类型：基本类型和复合类型。类型描述对象（1.8）、引用（8.3.2）或函数（8.3.5）。— 注结束 ]

39) 也就是说，一个将被隐式调用析构函数的对象——对于具有自动存储期的对象，在块退出时；对于具有线程存储期的对象，在线程退出时；或者对于具有静态存储期的对象，在程序退出时。

2 对于任何（基类子对象除外）类型 T 的 trivially copyable 对象，无论该对象是否持有类型 T 的有效值，构成该对象的底层字节（1.7）都可以复制到 char 或 unsigned char 数组中。40 如果 char 或 unsigned char 数组的内容复制回对象，则该对象随后将保持其原始值。[ 示例:

```
#define N sizeof(T)
char buf[N];
T obj;        // obj initialized to its original value
std::memcpy(buf, &obj, N); // between these two calls to std::memcpy,
                          // obj might be modified
std::memcpy(&obj, buf, N); // at this point, each subobject of obj of scalar type
                          // holds its original value
```

— 示例结束 ]

3 对于任何 trivially copyable 类型 T，如果两个指向 T 的指针指向不同的 T 对象 obj1 和 obj2，且 obj1 和 obj2 都不是基类子对象，如果构成 obj1 的底层字节（1.7）复制到 obj2，41 则 obj2 随后将保持与 obj1 相同的值。[ 示例:

```
T* tip;
T* t2p;
// provided that t2p points to an initialized object ...
std::memcpy(tip, t2p, sizeof(T));
// at this point, every subobject of trivially copyable type in *tip contains
// the same value as the corresponding subobject in *t2p
```

— 示例结束 ]

4 类型 T 的对象的对象表示是由类型 T 的对象占用的 N 个 unsigned char 对象组成的序列，其中 N 等于 sizeof(T)。对象的值表示是保存类型 T 值的位集合。对于 trivially copyable 类型，值表示是对象表示中确定一个值的位集合，该值是实现定义的值集合中的一个离散元素。42

5 已声明但未定义的类，或者未知大小或不完全元素类型的数组，是未完全定义的对象类型。43 未完全定义的对象类型和 void 类型是不完全类型（3.9.1）。对象不应定义为具有不完全类型。

6 类类型（如“class X”）在翻译单元的某一点可能是不完全的，而稍后变为完整；类型“class X”在两个点上是相同的类型。数组对象的声明类型可能是不完全类类型的数组，因此是不完全的；如果类类型在翻译单元中稍后完成，则数组类型变为完整；这两个点上的数组类型是相同的类型。数组对象的声明类型可能是未知大小的数组，因此在翻译单元的某一点是不完全的，而稍后变为完整；这两个点上的数组类型（“未知边界的 T 的数组”和“N 个 T 的数组”）是不同的类型。指向未知大小数组的指针的类型，或由 typedef 声明定义为未知大小数组的类型，不能被完成。[ 示例:

```
class X;             // X is an incomplete type
extern X* xp;        // xp is a pointer to an incomplete type
extern int arr[];    // the type of arr is incomplete
typedef int UNKA[];  // UNKA is an incomplete type
UNKA* arrp;          // arrp is a pointer to an incomplete type
```

40) 例如，通过使用库函数（17.6.1.2）std::memcpy 或 std::memmove。
41) 例如，通过使用库函数（17.6.1.2）std::memcpy 或 std::memmove。
42) 意图是 C++ 的内存模型与 ISO/IEC 9899 编程语言 C 的内存模型兼容。
43) 未完全定义的对象类型的实例的大小和布局是未知的。

§ 3.8

