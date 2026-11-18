

## 13 派生类 [class.derived]

1 在类定义中可以使用如下表示法指定基类列表：

```
base-clause:
   : base-specifier-list
base-specifier-list:
   base-specifier ... opt
   base-specifier-list , base-specifier ... opt
base-specifier:
   attribute-specifier-seq_opt class-or-decltype
   attribute-specifier-seq_opt virtual access-specifier_opt class-or-decltype
   attribute-specifier-seq_opt access-specifier virtual_opt class-or-decltype
class-or-decltype:
   nested-name-specifier_opt class-name
   nested-name-specifier template simple-template-id
   decltype-specifier
access-specifier:
   private
   protected
   public
```

可选的 attribute-specifier-seq 归属于 base-specifier。

2 class-or-decltype 应表示一个非未定义类的类类型（第12节）。由 base-specifier 的 class-or-decltype 所表示的类称为被定义类的直接基类。在查找基类名称期间，忽略非类型名称（6.3.10）。如果找到的名称不是类名，则程序格式错误。如果类 B 是类 D 的直接基类，或是 D 的某个基类的直接基类，则类 B 是类 D 的基类。如果类是基类但不是直接基类，则它是另一个类的间接基类。类被认为是从其（直接或间接）基类（直接或间接）派生的。[注：有关 access-specifier 的含义，参见第14节。——注结束] 除非在派生类中重新声明，否则基类的成员也被视为派生类的成员。基类中除了构造函数以外的成员被认为是由派生类继承的。基类的构造函数也可以如10.3.3所述被继承。继承的成员可以在表达式中以与派生类的其他成员相同的方式引用，除非它们的名称被隐藏或存在歧义（13.2）。[注：作用域解析运算符 ::（8.1）可用于显式引用直接或间接基类成员。这允许访问在派生类中被重新声明的名称。派生类本身可以在访问控制约束下作为基类；参见14.2。指向派生类的指针可以隐式转换为指向可访问无歧义基类的指针（7.11）。派生类类型的值可以绑定到可访问无歧义基类的引用（11.6.3）。——注结束]

3 base-specifier-list 指定派生类类型对象中包含的基类子对象的类型。[示例：

```
struct Base {
   int a, b, c;
};
struct Derived : Base {
   int b;
};
struct Derived2 : Derived {
    int c;
};
```

在此，类 Derived2 的对象将有一个类 Derived 的子对象，而该子对象又将有一个类 Base 的子对象。——示例结束]

4 后跟省略号的 base-specifier 是一个包展开（17.5.3）。

5 基类子对象在最派生对象（4.5）中分配的顺序未指定。[注：派生类及其基类子对象可以用有向无环图（DAG）表示，其中箭头表示“直接派生自”。箭头在内存中不一定有物理表示。子对象的 DAG 通常被称为“子对象格”。

![](img/c455f22c7e906492749bb3354ef70ec6_267_0.png)

图 2 — 有向无环图

——注结束]

6 [注：表示基类的对象的初始化可以在构造函数中指定；参见15.6.2。——注结束]

7 [注：基类子对象的布局（6.7）可能与同类型最派生对象的布局不同。基类子对象的多态行为（15.7）可能与同类型最派生对象的多态行为不同。基类子对象的大小可能为零（第12节）；但是，两个具有相同类类型且属于同一最派生对象的子对象不得分配在同一地址（8.10）。——注结束]

### 13.1 多重基类 [class.mi]

1 一个类可以从任意数量的基类派生。[注：使用多个直接基类通常称为多重继承。——注结束] [示例：

```
class A { /* ... */ };
class B { /* ... */ };
class C { /* ... */ };
class D : public A, public B, public C { /* ... */ };
```

——示例结束]

2 [注：派生顺序无关紧要，除非由构造函数初始化（15.6.2）、清理（15.4）和存储布局（12.2, 14.1）的语义规定。——注结束]

3 一个类不得被指定为派生类的直接基类多次。[注：一个类可以多次作为间接基类，并且可以既是直接基类又是间接基类。对这样的类能做的事情有限。直接基类的非静态数据成员和成员函数不能在派生类的作用域中引用。但是，静态成员、枚举和类型可以明确地引用。——注结束] [示例：

```
class X { /* ... */ };
class Y : public X, public X { /* ... */ }; // ill-formed
class L { public: int next; /* ... */ };
class A : public L { /* ... */ };
class B : public L { /* ... */ };
class C : public A, public B { void f(); /* ... */ }; // well-formed
class D : public A, public B { void f(); /* ... */ }; // well-formed
```

——示例结束]

4 不包含关键字 virtual 的基类说明符指定非虚基类。包含关键字 virtual 的基类说明符指定虚基类。对于最派生类的类格中每个不同的非虚基类出现，最派生对象（4.5）应包含该类型的一个相应的不同基类子对象。对于每个指定为 virtual 的不同基类，最派生对象应包含该类型的单个基类子对象。

5 [注：对于类类型 C 的对象，C 的类格中每个不同的（非虚）基类 L 出现与类型 C 的对象中的一个不同的 L 子对象一一对应。给定上面定义的类 C，类 C 的对象将有两个类 L 的子对象，如图 3 所示。

![](img/c455f22c7e906492749bb3354ef70ec6_268_0.png)

图 3 — 非虚基

在这样的格中，可以使用显式限定来指定所指的子对象。函数 C::f 的函数体可以引用每个 L 子对象的成员 next：
`void C::f() { A::next = B::next; }` // well-formed
如果没有 A:: 或 B:: 限定符，上面的 C::f 定义将因歧义（13.2）而格式错误。——注结束]

6 [注：相比之下，考虑带有虚基类的情况：

```
class V { /* ... */ };
class A : virtual public V { /* ... */ };
class B : virtual public V { /* ... */ };
class C : public A, public B { /* ... */ };
```

![](img/c455f22c7e906492749bb3354ef70ec6_268_1.png)

图 4 — 虚基

对于类类型 C 的对象 c，类型 V 的单个子对象由 c 的每个具有类型 V 虚基类的基类子对象共享。给定上面定义的类 C，类 C 的对象将有一个类 V 的子对象，如图 4 所示。——注结束]

7 [注：一个类可以同时具有给定类型的虚基类和非虚基类。

```
class B { /* ... */ };
class X : virtual public B { /* ... */ };
class Y : virtual public B { /* ... */ };
class Z : public B { /* ... */ };
class AA : public X, public Y, public Z { /* ... */ };
```

对于类 AA 的对象，AA 的类格中基类 B 的所有虚出现对应于类型 AA 对象中的单个 B 子对象，而 AA 的类格中每个其他（非虚）基类 B 出现与类型 AA 对象中的一个不同的 B 子对象一一对应。给定上面定义的类 AA，类 AA 有两个类 B 的子对象：Z 的 B 以及 X 和 Y 共享的虚 B，如图 5 所示。

![](img/c455f22c7e906492749bb3354ef70ec6_269_0.png)

图 5 — 虚基和非虚基

——注结束]

### 13.2 成员名称查找 [class.member.lookup]

1 成员名称查找确定类作用域（6.3.7）中名称（id-expression）的含义。名称查找可能导致歧义，在这种情况下程序格式错误。对于 id-expression，名称查找从 this 的类作用域开始；对于 qualified-id，名称查找从 nested-name-specifier 的作用域开始。名称查找在访问控制（6.4，第14节）之前进行。

2 以下步骤定义了类作用域 C 中成员名称 f 的名称查找结果。

3 C 中 f 的查找集，称为 S(f, C)，由两个组件集组成：声明集，即名为 f 的成员集合；以及子对象集，即找到这些成员声明（可能包括 using-声明）的子对象集合。在声明集中，using-声明被替换为由派生类成员未隐藏或未重写的指定成员集合（10.3.3），类型声明（包括注入的类名）被替换为它们所指定的类型。S(f, C) 的计算如下：

4 如果 C 包含名称 f 的声明，则声明集包含在 C 中声明的满足查找所在语言构造要求的每个 f 声明。[注：例如，在 elaborated-type-specifier（6.4.4）或 base-specifier（第13节）中查找名称时，忽略所有非类型声明，而在 nested-name-specifier（6.4.3）中查找名称时，忽略函数、变量和枚举声明。另一个示例是，在 using-声明（10.3.3）中查找名称包括类或枚举的声明，该类或枚举通常会被同一作用域中该名称的另一个声明隐藏。——注结束] 如果生成的声明集不为空，则子对象集包含 C 本身，计算完成。

5 否则（即，C 不包含名称 f 的声明或生成的声明集为空），S(f, C) 初始为空。如果 C 有基类，则在每个直接基类子对象 Bi 中计算 f 的查找集，并依次将每个这样的查找集 S(f, Bi) 合并到 S(f, C) 中。

