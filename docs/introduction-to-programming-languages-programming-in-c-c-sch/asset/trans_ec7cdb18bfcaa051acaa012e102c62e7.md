

![](img/2d62ff58ee858b9744f03ead2bbceaf2_205_0.png)

图 3.8. 不同对象被链接到同一列表中。

将不同节点插入链表后，我们可以使用以下代码，通过指向 Personnel 对象的指针 pI 来打印 Personnel 对象（根节点）中定义的成员：

```
PersonnelNode *pn;
for (pn = head; pn != NULL; pn = pn->next) { // traverse the linked list
    Personnel *pl = pn->pNode; // pl is a Personnel class pointer
    cout << "name = " << pl->pName << endl;
    cout << "id = " << pl->pId << endl;
    cout << "birthday = " << pl->pBirthday << endl;
    cout << "Contact->address = " << pl->pContact->pAddress << endl;
    cout << "Contact->phone = " << pl->pContact->pPhone << endl;
    cout << "Contact->email = " << pl->pContact->pEMail << endl;
}
```

现在的问题是，我们能否添加以下语句来打印 Student 类中定义的成员？

```
cout << "GPA = " << pl->GPA << endl;
cout << "department = " << pl->department << endl;
```

答案是否定的，因为 C++ 中的类型检查机制将阻止我们使用 Personnel 指针 pl 访问基类 Personnel 中不存在的成员（参见下一小节）。为了打印链表中不同类型节点的完整信息，我们在层次结构中的每个类中定义了一个虚函数 display()。当 pl 指向某个特定对象时，将调用该对象类中专门定义的 display() 函数，如下面的代码片段所示：

```
PersonnelNode *pn;
for (pn = head; pn != 0; pn = pn->pNext) {
    Personnel *pl = pn->pNode; // pl can point to any object
    pl->display(); // the function defined in current class is invoked
}
```

由于 Personnel 类也具有 display() 函数，编译器不会报错。但是，由于 display() 在派生类中被重新定义，多态性将导致调用重新定义的 display() 函数，从而允许打印节点特定的信息。例如，Student 类中的 display() 函数可以定义如下，其中可以打印类特定的成员 GPA 和 major。

```
Student::display() {
    cout << "name = " << name << endl;
    cout << "id = " << id << endl;
    cout << "birthday = " << birthday << endl;
    cout << "Contact->address = " << Contact->address << endl;
    cout << "Contact->phone = " << Contact->phone << endl;
    cout << "Contact->email = " << Contact->email << endl;
    cout << "GPA = " << GPA << endl;
}
```

## 3.4.5 多态与类型检查

如前一小节所示，虽然多态性允许我们将指针从基类对象移动到派生类对象，但它只允许我们访问从基类继承的成员。它不允许我们访问在派生类中定义的新成员。请观察以下进一步示例：

```
Personnel *p = new Personnel(); // link a Personnel object to p.
Employee *e = new Employee(); // link an Employee object to e.
Faculty *f = new Faculty(); // link a Faculty object to f.
```

然后，根据多态性，我们可以使用指针 p 访问派生类的对象：

```
p = e; // p is now pointing to the object pointed by e.
p->id = 123; // Now we use p to access members in Employee object.
p = f; // p is now pointing to the object pointed by f.
p->id = 124; // Now we use p to access members in Faculty object.
```

但是，我们不能访问基类中不存在的成员。例如，如果我们在程序中编写以下语句：

```
p = e;
strcpy(p->department, "computer science");
```

将会出现编译错误。原因是：C++ 中的类本质上是用户定义的类型。编译器强制执行静态类型检查。在将 Personnel 类指针移动到 Employee 类的对象并访问 p->id 后，编译器会认为我们仍在访问 Personnel 类的成员，因此不会报错。但是，如果我们尝试访问 p->department，编译器将无法在 Personnel 类中找到成员 department，因此编译器将报告编译错误。

## 3.4.6 多态与后期绑定

当成员函数被声明为虚函数时，将使用后期绑定；也就是说，函数名将绑定到存储函数代码的实际内存位置，绑定发生在程序执行期间，而非编译期间。在执行阶段将名称绑定到其内存位置称为后期绑定或动态绑定。如果应用了后期绑定，函数可以被重新定义。另一方面，在编译阶段将名称绑定到其内存位置称为早期绑定或静态绑定。如果应用了早期绑定，成员不能被重新定义。在 C++ 中，只有成员函数可以动态绑定。数据成员只能静态绑定。早期绑定被视为命令式编程范式的特征，而后期绑定被视为面向对象编程范式的特征。在 Java 中，后期绑定默认应用于类的所有成员函数。如果您特别希望对成员函数应用早期绑定，必须使用关键字“final”来强制执行早期绑定。只有应用了后期绑定，多态函数调用才有可能。

为什么需要早期绑定？例如，如果您在类中编写一个密码验证成员函数，并且不希望任何人在派生类中重新定义/覆盖该函数，可以应用早期绑定以防止覆盖。早期绑定的另一个优势是其效率。执行期间的后期绑定效率低于早期绑定。出于效率考虑，C++ 默认对类的所有成员应用早期绑定。如果您特别希望对成员函数应用后期绑定，必须使用关键字“virtual”来强制执行后期绑定。

## 3.4.7 C++ 中的类型转换

在 C 中，我们可以简单地将目标类型放在变量前面，以在语法 (type) variable 或 type (variable) 中将变量类型更改为目标类型。例如：

```
int x = 7;
double f = (double) x + 5;
```

尽管 C 风格的转换可以在 C++ 中使用，但 C++ 有一套自己的转换函数。最常用于实现上述转换的是：

```
int x = 7;
double f = static_cast<double>(x);
```

C++ 中可用于转换变量或对象的选项包括：

- const_cast：它将变量或对象转换为常量。如果您希望在编程执行的某个点之前允许变量或对象可修改，但在该点将其视为常量，则此转换很有用。

- static_cast：它删除类型限制，以允许对象作为不同的对象使用，只要源类型和目标类型的结构等效。static_cast 是转换的常见用途，在大多数情况下都有效。static_cast 由编译器进行类型检查且是安全的。只有在 static_cast 不起作用时，才应考虑其他选项。

- dynamic_cast：它通常用于在继承层次结构中的类之间转换指针。有两个常见的应用。(1) 多态性允许使用基类指针指向其派生类的对象。为了使用派生类的指针指向其基类的对象，可以使用 dynamic_cast。(2) 它可以用于将基类指针转换为派生类，以完全访问派生类中的所有成员。此外，它还可以用于转换继承层次结构中的指针，不仅可以上下转换，还可以横向转换。但这不是常见用法。dynamic_cast 不由编译器进行类型检查，程序员负责程序的动态行为。图 3.9 显示了应用 dynamic_cast 的示例。

- reinterpret_cast：这是 dynamic_cast 的一个更强大但更危险的版本。它可以应用于转换不仅指针，而且对象。它可以通过截断转换具有不同类型和不同大小的不相关对象。它可以在内存使用方面将较大的对象转换为较小的对象。如果执行了截断，则对象无法转换回原始类型。除非静态转换和动态转换都不起作用，否则请避免使用此转换。

![](img/2d62ff58ee858b9744f03ead2bbceaf2_208_0.png)

图 3.9. 沿继承层次结构的常见 dynamic_cast。

以下代码片段显示了在由三个类 A、B 和 C 组成的继承层次结构中上下移动指针，其中 A 是基类，B 从 A 派生，C 从 B 派生。我们为每个类声明一个指针：ap、bp 和 cp。我们使用 ap 指针访问类 B 和 C 的对象。多态性允许 A 的指针在不使用转换的情况下访问类 B 和 C 的对象。然后我们使用 cp 指针访问 B 和 C 的对象。在这种情况下，需要转换。我们在访问对象之前使用 static_cast 将 A 和 B 的对象转换为类型 C。

```
#include <iostream>
using namespace std;
class A {
public: virtual void display() { // virtual method to be redefined
    char s0 = 'A';
    cout << s0 << " in class A display\n";
};
class B : public A {
    char s1 = 'B';
public: void display() {
        cout << s1 << " in class B display\n";
};
class C : public B {
    char s2 = 'C';
public: void display() {
        cout << s2 << " in class C display\n";
};
int main() {
A *ap, objA;
B* bp = new B();
```

