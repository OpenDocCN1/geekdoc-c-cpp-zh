

5 如果 T 是“指向 cv1 B 的指针”，且 v 的类型为“指向 cv2 D 的指针”，其中 B 是 D 的基类，则结果是指向 v 所指向的 D 对象的唯一 B 子对象的指针。同样，如果 T 是 cv1 B 的引用，且 v 的类型为 cv2 D，其中 B 是 D 的基类，则结果是 v 所引用的 D 对象的唯一 B 子对象 [^69]。在指针和引用两种情况下，如果 cv2 的 cv 限定比 cv1 更严格，或者 B 是 D 的不可访问或歧义基类，则程序是非良构的。[ 示例：

```
struct B { };
struct D : B { };
void foo(D* dp) {
    B* bp = dynamic_cast<B*>(dp); // equivalent to B* bp = dp;
}
```

[示例结束]

6 否则，v 应为指向多态类型（10.3）的指针或多态类型的广义左值（glvalue）。

7 如果 T 是“指向 cv void 的指针”，则结果是指向 v 所指向的最派生对象的指针。否则，将执行运行时检查，以查看 v 所指向或引用的对象是否可以转换为 T 所指向或引用的类型。

8 如果 C 是 T 所指向或引用的类类型，则运行时检查在逻辑上按以下方式执行：

- 如果，在 v 所指向（引用）的最派生对象中，v 指向（引用）某个 C 对象的公有基类子对象，并且仅从 v 所指向（引用）的子对象派生出一个类型为 C 的对象，则结果指向（引用）该 C 对象。

- 否则，如果 v 指向（引用）最派生对象的公有基类子对象，并且最派生对象的类型具有一个类型为 C、无歧义且公有的基类，则结果指向（引用）最派生对象的 C 子对象。

- 否则，运行时检查失败。

9 对指针类型的失败转换，其值为所需结果类型的空指针值。对引用类型的失败转换将抛出一个类型为 std::bad_cast（18.7.3）的异常（15.1），该异常类型可与类型为 std::bad_cast 的处理程序（15.3）匹配。

[ 示例：

```
class A { virtual void f() {}; };
class B { virtual void g() {}; };
class D : public virtual A, private B { };
void g() {
    D d;
    B* bp = (B*)&d; // cast needed to break protection
    A* ap = &d; // public derivation, no cast needed
    D* dr = dynamic_cast<D*>(&bp); // fails
    ap = dynamic_cast<A*>(bp); // fails
    bp = dynamic_cast<B*>(ap); // fails
    ap = dynamic_cast<A*>(&d); // succeeds
    bp = dynamic_cast<B*>(&d); // ill-formed (not a runtime check)
}
```

```
class E : public D, public B { };
class F : public E, public D { };
void h() {
    F f;
    A* ap = &f; // succeeds: finds unique A
    D* dp = dynamic_cast<D*>(&ap); // fails: yields null; f has two D subobjects
    E* ep = (E*)ap; // ill-formed: cast from virtual base
    E* ep1 = dynamic_cast<E*>(ap); // succeeds
}
```

— 示例结束] [注：12.7 描述了对构造或销毁中的对象应用 dynamic_cast 的行为。— 注结束]

69) v 所指向或引用的最派生对象（1.8）可以包含其他作为基类的 B 对象，但这些对象将被忽略。

## 5.2.8 类型识别

typeid 表达式的结果是一个左值，其静态类型为 const std::type_info（18.7.2），动态类型为 const std::type_info 或 const name，其中 name 是从 std::type_info 公开派生的实现定义类，用于保留 18.7.2 中描述的行为。该左值所引用对象的生存期延伸至程序结束。在程序结束时是否为 std::type_info 对象调用析构函数是未指定的。

当 typeid 应用于类型为多态类类型（10.3）的广义左值表达式时，结果引用一个 std::type_info 对象，表示广义左值所引用的最派生对象（1.8）（即动态类型）的类型。如果广义左值表达式是通过对指针应用一元 * 运算符获得，且该指针为空指针值（4.11），则 typeid 表达式抛出一个类型为 std::bad_typeid 异常（18.7.4）的异常（15.1），该异常类型可与类型为 std::bad_typeid 的处理程序匹配。

当 typeid 应用于非多态类类型的广义左值以外的表达式时，结果引用一个 std::type_info 对象，表示该表达式的静态类型。左值到右值（4.1）、数组到指针（4.2）和函数到指针（4.3）转换不应用于该表达式。如果表达式是 prvalue，则应用临时材料化转换（4.4）。该表达式是未求值操作数（第 5 章）。

当 typeid 应用于 type-id 时，结果引用一个 std::type_info 对象，表示该 type-id 的类型。如果 type-id 的类型是对可能带 cv 限定类型的引用，则 typeid 表达式的结果引用一个 std::type_info 对象，表示被引用的 cv 非限定类型。如果 type-id 的类型是类类型或对类类型的引用，则该类应是完全定义的。

如果表达式或 type-id 的类型是带 cv 限定的类型，则 typeid 表达式的结果引用一个 std::type_info 对象，表示 cv 非限定类型。[ 示例：

```
class D { /* ... */ };
D d1;
const D d2;
typeid(d1) == typeid(d2); // yields true
typeid(D) == typeid(const D); // yields true
typeid(D) == typeid(d2); // yields true
typeid(D) == typeid(const D&); // yields true
```

— 示例结束]

如果在使用 typeid 之前未包含头文件 <typeinfo>（18.7.2），则程序是非良构的。

[注：12.7 描述了对构造或销毁中的对象应用 typeid 的行为。— 注结束]

## 5.2.9 静态转换

表达式 static_cast<T>(v) 的结果是将表达式 v 转换为类型 T 的结果。如果 T 是左值引用类型或对函数类型的右值引用，则结果是左值；如果 T 是对对象类型的右值引用，则结果是 xvalue；否则，结果是 prvalue。static_cast 运算符不得去除 const 限定（5.2.11）。

70) 此类类的推荐名称为 extended_type_info。
71) 如果 p 是指针类型的表达式，则 *p、(*p).(*p)、(*(*p)) 等等均满足此要求。

2 类型为“cv1 B”的左值（其中 B 是类类型）可以转换为类型“cv2 D 的引用”（其中 D 是从 B 派生的类（第 10 章）），前提是 cv2 与 cv1 具有相同的 cv 限定或比 cv1 具有更严格的 cv 限定。如果 B 是 D 的虚基类或 D 的虚基类的基类，或者不存在从“指向 D 的指针”到“指向 B 的指针”的有效标准转换（4.11），则程序是非良构的。类型为“cv1 B”的左值可以转换为类型“cv2 D 的右值引用”，其约束与类型为“cv1 B”的左值相同。如果类型为“cv1 B”的对象实际上是类型为 D 的对象的子对象，则结果引用类型为 D 的封闭对象。否则，行为是未定义的。[ 示例：

```
struct B { };
struct D : public B { };
D d;
B&br = d;
```

```
static_cast<D&>(br); // produces lvalue to the original d object
```

— 示例结束]

3 如果“cv2 T2”与“cv1 T1”引用兼容（8.6.3），则类型为“cv1 T1”的左值可以转换为类型“cv2 T2 的右值引用”。如果该值不是位段，则结果引用该对象或其指定的基类子对象；否则，将左值到右值转换（4.1）应用于位段，并将生成的 prvalue 用作本节其余部分中 static_cast 的表达式。如果 T2 是 T1 的不可访问（第 11 章）或歧义（10.2）基类，则需要进行此类转换的程序是非良构的。

4 如果存在从 e 到 T 的隐式转换序列（13.3.3.1），或者从 e 对类型 T 的对象或引用进行直接初始化（8.6）的重载解析会找到至少一个可行函数（13.3.2），则表达式 e 可以显式转换为类型 T。如果 T 是引用类型，其效果等同于执行声明和初始化

```
T t(e);
```

（针对某个虚构的临时变量 t（8.6）），然后将该临时变量用作转换的结果。否则，结果对象从 e 进行直接初始化。[注：尝试将类类型的表达式转换为不可访问或歧义的基类时，转换是非良构的。— 注结束]

5 否则，static_cast 应执行下列转换之一。不得使用 static_cast 显式执行其他转换。

6 任何表达式都可以显式转换为类型 cv void，在这种情况下，它成为一个被丢弃值的表达式（第 5 章）。[注：但是，如果该值位于临时对象（12.2）中，则该对象的析构函数将在通常时间执行，并且对象的值会被保留，以便执行析构函数。— 注结束]

7 可以使用 static_cast 显式执行不包含左值到右值（4.1）、数组到指针（4.2）、函数到指针（4.3）、空指针（4.11）、空成员指针（4.12）、布尔（4.41）或函数指针（4.13）转换的任何标准转换序列（第 4 章）的逆转换。如果程序使用 static_cast 执行非良构标准转换序列的逆转换，则程序是非良构的。[ 示例：

```
struct B { };
struct D : private B { };
void f() {
    static_cast<D*>(B*0); // error: B is a private base of D
    static_cast<int B::*>(int D::*0); // error: B is a private base of D
}
```

— 示例结束]

8 左值到右值（4.1）、数组到指针（4.2）和函数到指针（4.3）转换应用于操作数。此类 static_cast 受限于显式转换不得去除 const 限定（5.2.11），并受以下针对特定情况的附加规则约束：

