

## 语义与性能

反对静态方法绑定（因而支持基于引用对象类型的动态绑定）的主要论点是，静态方法剥夺了派生类对其自身状态一致性的控制权。例如，假设我们正在构建一个包含 text_file 类的 I/O 库：

### 示例 10.39 动态绑定的必要性

```cpp
class text_file {
    char *name;
    long position;      // file pointer
public:
    void seek(long whence);
    ...
};
```

现在假设我们有一个名为 read_ahead_text_file 的派生类：

```cpp
class read_ahead_text_file : public text_file {
    char *upcoming_characters;
public:
    void seek(long whence);     // redefinition
    ...
};
```

read_ahead_text_file::seek 的代码无疑需要修改缓存的 upcoming_characters 的值。然而，如果该方法不是动态分派的，我们就无法保证会发生这种情况：如果我们将 read_ahead_text_file 的引用传递给一个期望 text_file 引用作为参数的子程序，并且该子程序随后调用 seek，我们将得到基类中 seek 的版本。

不幸的是，正如我们将在 10.4.3 节中看到的，动态方法绑定会带来运行时开销。虽然这种开销通常较小，但对于性能关键型应用中的小型子程序来说，这仍然是一个问题。Smalltalk、Objective-C、Python 和 Ruby 对所有方法都使用动态方法绑定。Java 和 Eiffel 默认使用动态方法绑定，但允许单个方法（以及在 Java 中的类）被标记为 final（Java）或 frozen（Eiffel），在这种情况下，它们不能被派生类重写，因此可以采用优化后的实现。Simula、C++、C# 和 Ada 95 默认使用静态方法绑定，但允许程序员在需要时指定动态绑定。在这些后一种语言中，通常会区分重写使用动态绑定的方法和（仅）重新定义使用静态绑定的方法。为清晰起见，C# 要求在派生类中的方法重写或重新定义（分别）基类中同名方法时，必须显式使用关键字 override 和 new。Java 和 C++11 有类似的注解，其使用被鼓励但不是强制性的。

### 10.4.1 虚方法与非虚方法

在默认使用静态方法绑定的 Simula、C++ 和 C# 中，程序员可以通过将特定方法标记为 virtual 来指定这些方法应使用动态绑定。对虚方法的调用将在运行时根据对象的类（而不是引用的类型）分派到相应的实现。在 C++ 和 C# 中，关键字 virtual 放在子程序声明之前。

### 示例 10.40 C++ 和 C# 中的虚方法

```cpp
class person {
public:
    virtual void print_mailing_label();
    ...
}
```

Ada 95 采用了不同的方法。Ada 95 程序员不是将动态分派与特定方法关联，而是将其与某些引用关联。在我们的邮寄标签示例中，形式参数或访问变量（指针）可以声明为类广泛类型 person'Class，在这种情况下，对该参数或变量的所有方法的所有调用都将根据其引用的对象的类进行分派：

### 示例 10.41 Ada 95 中的类广泛类型

```ada
type person is tagged record ...
type student is new person with ...
type professor is new person with ...
procedure print_mailing_label(r : person) is ...
procedure print_mailing_label(s : student) is ...
procedure print_mailing_label(p : professor) is ...
procedure print_appropriate_label(r : person'Class) is
begin
    print_mailing_label(r);
    -- calls appropriate overloaded version, depending
    -- on type of r at run time
end print_appropriate_label;
```

### 10.4.2 抽象类

在大多数面向对象语言中，可以省略基类中虚方法的方法体。在 Java 和 C# 中，通过将类和缺失的方法都标记为 abstract 来实现这一点：

### 示例 10.42 Java 和 C# 中的抽象方法

5 C++ 在某些情况下也使用 virtual 关键字来在派生类声明的头部前缀基类名称。这种用法支持非常不同的目的，即共享多重继承，我们将在 C-10.6.3 节中讨论。

```java
abstract class person {
...
public abstract void print_mailing_label();
...}
```

### 示例 10.43 C++ 中的抽象方法

C++ 的表示法不太直观：在子程序声明后跟一个对零的“赋值”：

```cpp
class person {
...
public:
virtual void print_mailing_label() = 0;
...}
```

C++ 将抽象方法称为纯虚方法。

无论声明语法如何，如果类至少有一个抽象方法，则该类被称为抽象类。不可能声明抽象类的对象，因为它将缺少至少一个成员。抽象类的唯一目的是作为其他具体类的基类。具体类（或其中一个中间祖先）必须为其继承的每个抽象方法提供真实定义。基类中存在抽象方法为动态方法绑定提供了一个“钩子”；它允许程序员编写调用基类对象（引用）方法的代码，假设适当的具体方法将在运行时被调用。除了抽象方法之外没有任何成员（没有字段或方法体）的类，在 Java、C# 和 Ada 2005 中称为接口。它们支持一种受限的“混入”形式的多重继承，我们将在 10.5.6 节中讨论。

6 其他语言的术语有所不同。在 Eiffel 中，接口称为完全延迟类。在 Scala 中，它被称为 trait。

### 10.4.3 成员查找

使用静态方法绑定时（如在 Simula、C++、C# 或 Ada 95 中），编译器始终可以根据所使用的变量的类型确定调用哪个版本的方法。然而，使用动态方法绑定时，引用或指针变量所引用的对象必须包含足够的信息，以允许编译器生成的代码在运行时找到正确的方法版本。最常见的实现是使用一个记录来表示每个对象，其第一个字段包含对象类的虚方法表（vtable）的地址（参见图 10.3）。vtable 是一个数组，其第 i 个条目指示对象第 i 个虚方法的代码地址。给定具体类的所有对象共享同一个 vtable。

### 示例 10.44 虚方法表

### 示例 10.45 虚方法调用的实现

假设方法的 this（self）指针通过寄存器 r1 传递，m 是类 foo 的第三个方法，f 是指向类 foo 对象的指针。那么调用 f->m() 的代码大致如下：

```cpp
class foo {
int a;
double b;
char c;
public:
virtual void k( ...
virtual int l( ...
virtual void m( ...
virtual double n( ...
...
} F;
```

![](img/9006e3c672726689767509b65c889202_542_0.png)

图 10.3 虚方法的实现。对象 F 的表示以类 foo 的 vtable 地址开头。（该类的所有对象都将指向同一个 vtable。）vtable 本身由一个地址数组组成，每个地址对应类中每个虚方法的代码。F 的其余部分由其字段的表示组成。

```cpp
class bar : public foo {
int w;
public:
void m() override;
virtual double s( ...
virtual char *t( ...
...
} B;
```

![](img/9006e3c672726689767509b65c889202_542_1.png)

图 10.4 单继承的实现。与图 10.3 类似，对象 B 的表示以其类的 vtable 地址开头。表中的前四个条目表示与 foo 相同的成员，但其中一个—m—已被重写，现在包含不同子程序代码的地址。bar 的其他字段在 B 的表示中紧跟从 foo 继承的字段；bar 类 vtable 中的其他虚方法紧跟从 foo 继承的虚方法。

```
r1 := f        --- vtable address
r2 := *r1
r2 := r2 + (3 - 1) × 4        --- assuming 4 = sizeof (address)
call *r2
```

在典型的现代机器上，这种调用序列比对静态标识方法的调用多两条指令（两者都访问内存）。只要编译器能够在编译时推断相关对象的类型，就可以避免额外的开销。对于对象值变量（而非引用和指针）的方法调用，这种推断是微不足道的。

### 示例 10.46 单继承的实现

如果 bar 从 foo 派生，我们将其额外字段放在表示它的“记录”末尾。我们通过复制 foo 的 vtable 来创建 bar 的 vtable，替换 bar 重写的任何虚方法的条目，并追加 bar 引入的任何虚方法的条目（参见图 10.4）。如果我们有一个 bar 类的对象，可以安全地将其地址赋给类型为 foo* 的变量。

