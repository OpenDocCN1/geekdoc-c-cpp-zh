

```
V get(K);
);
```

```
void g(Map<const char*, int>& m) {
    int i = m.get("Nicholas");
}
```

从 Map<const char*, int>::get() 处调用 lt.get() 会将 List<int>::get() 放置在命名空间 N 中，而不是全局命名空间。— 示例结束]

12 如果以需要使用默认实参的方式调用函数模板 f，则会查找依赖名称，检查语义约束，并对默认实参中使用的任何模板进行实例化，仿佛该默认实参是用于与函数模板 f 在该点所具有的相同作用域、相同模板参数和相同访问权限的函数模板特例化中使用的初始化器。此分析称为默认实参实例化。随后，实例化的默认实参将用作 f 的实参。

13 每个默认实参均独立实例化。[示例：

```
template<class T> void f(T x, T y = ydef(T()), T z = zdef(T()));
class A { };
A zdef(A);
void g(A a, A b, A c) {
    f(a, b, c); // no default argument instantiation
    f(a, b); // default argument z = zdef(T()) instantiated
    f(a); // ill-formed: ydef is not declared
}
```

— 示例结束]

14 [注：14.6.4.1 定义了模板特例化的实例化点。— 注结束]

15 存在一个实现定义的数量，用于指定递归实例化的总深度限制，这可能涉及多个模板。实例化中的无限递归结果是未定义的。[示例：

```
template<class T> class X {
    X<T>* p; // OK
    X<T*> a; // implicit generation of X<T> requires
    // the implicit instantiation of X<T*> which requires
    // the implicit instantiation of X<T*> which ...
};
```

— 示例结束]

## 14.7.2 显式实例化

1 类、函数或成员模板特例化可以从其模板中显式实例化。类模板的成员函数、成员类或静态数据成员可以从与其类模板关联的成员定义中显式实例化。函数模板或类模板的成员函数的显式实例化不得使用 inline 或 constexpr 说明符。

2 显式实例化的语法为：

### explicit-instantiation:
extern-opt template declaration

显式实例化有两种形式：显式实例化定义和显式实例化声明。显式实例化声明以 **extern** 关键字开头。

3 如果显式实例化是针对类或成员类，则声明中的 elaborated-type-specifier 应包含 simple-template-id。如果显式实例化是针对函数或成员函数，则声明中的 unqualified-id 应为 template-id，或者在所有模板实参均可推断时为 template-name 或 operator-function-id。[注：声明可声明 qualified-id，在此情况下，qualified-id 的 unqualified-id 必须为 template-id。— 注结束] 如果显式实例化是针对类模板特例化的成员函数、成员类或静态数据成员，则成员名称的 qualified-id 中的类模板特例化名称应为 simple-template-id。显式实例化应出现在其模板的封闭命名空间中。如果显式实例化中声明的名称是非限定名称，则显式实例化应出现在其模板声明所在的命名空间中，或者，如果该命名空间是内联命名空间（7.3.1），则出现在其封闭命名空间集中的任何命名空间中。[注：关于声明符中的限定名称，参见 8.3。— 注结束] [示例：

```
template<class T> class Array { void mf(); };
template void Array<int>::mf();
template void Array<char>::mf();
```

```
template<class T> void sort(Array<T>& v) { /* ... */ }
template void sort(Array<char>&); // argument is deduced here
```

```
namespace N {
    template<class T> void f(T&) {}
}
template void N::f<int>(int&);
```
— 示例结束]

4 函数模板、类模板的成员函数或静态数据成员，或类或类模板的成员函数模板的声明应先于该实体的显式实例化。类模板、类模板的成员类，或类或类模板的显式类模板的定义应先于该实体的显式实例化，除非该显式实例化之前是带有相同模板实参的该实体的显式特例化。如果显式实例化的声明命名了一个隐式声明的特殊成员函数（第12节），则程序形式不正确。

5 对于给定的一组模板实参，如果模板的显式实例化出现在该模板的显式特例化声明之后，则该显式实例化无效。否则，函数模板、成员函数模板，或类模板的成员函数或静态数据成员的显式实例化定义，应出现在对其进行显式实例化的每个翻译单元中。

6 类或函数模板特例化的显式实例化位于定义模板的命名空间中。类模板成员的显式实例化位于定义封闭类模板的命名空间中。成员模板的显式实例化位于定义封闭类或类模板的命名空间中。[示例：

```
namespace N {
    template<class T> class Y { void mf() {} };
}
template class Y<int>; // error: class template Y not visible
```

```
// in the global namespace

using N::Y;
template class Y<int>;          // error: explicit instantiation outside of the
                                // namespace of the template

template class N::Y<char*>;     // OK: explicit instantiation in namespace N
template void N::Y<double>::mf(); // OK: explicit instantiation
                                // in namespace N
— 示例结束]

7 在函数模板特例化或成员函数模板特例化的显式实例化中，尾随模板实参可以留空，前提是它可以从函数参数的类型中推断（14.8.2）。[示例：

```
template<class T> class Array { ... };
template<class T> void sort(Array<T>& v) { /* ... */ }

// instantiate sort(Array<int>) – template-argument deduced
template void sort<>(Array<int>&);
```
— 示例结束]

8 命名类模板特例化的显式实例化，也是对其每个成员（不包括从基类继承的成员）的同类（声明或定义）显式实例化，前提是这些成员在包含显式实例化的翻译单元中之前未被显式特例化，除非如下文所述。[注：此外，它通常还会对类的某些实现相关数据进行显式实例化。— 注结束]

9 命名类模板特例化的显式实例化定义会显式实例化该类模板特例化，并且仅是对在实例化点已定义的那些成员的显式实例化定义。

10 除内联函数和类模板特例化外，显式实例化声明的作用是抑制其所指实体的隐式实例化。[注：其意图是，作为显式实例化声明对象的内联函数在被 odr-使用（3.2）时仍会被隐式实例化，以便其函数体可被考虑内联，但不会在翻译单元中生成该内联函数的外部副本。— 注结束]

11 如果一个实体在同一翻译单元中既是显式实例化声明的对象，也是显式实例化定义的对象，则定义应位于声明之后。作为显式实例化声明对象且在翻译单元中以其他方式会导致隐式实例化（14.7.1）的方式被使用的实体，应在程序的某处成为显式实例化定义的对象；否则程序形式不正确，无需诊断。[注：此规则也适用于内联函数，尽管对此类实体的显式实例化声明没有其他规范性效果。这是为了确保，如果在选择抑制体外函数体的翻译单元中获取了内联函数的地址，则另一个翻译单元将提供该函数体。— 注结束] 显式实例化声明不得命名具有内部链接的模板的特例化。

12 用于指定显式实例化的名称不适用通常的访问检查规则。[注：特别是，函数声明符（包括参数类型、返回类型和异常规范）中使用的模板实参和名称可能是通常不可访问的私有类型或对象，且模板可能是通常不可访问的成员模板或成员函数。— 注结束]

