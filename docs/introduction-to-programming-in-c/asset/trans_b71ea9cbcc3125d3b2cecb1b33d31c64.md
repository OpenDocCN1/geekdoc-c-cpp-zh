

本示例定义了两个类，它们之间存在组合关系。第一个类（Dept）没有定义对第二个类的引用。然而，第二个类（Employee）定义了一个名为 deptno 的指针数据成员，用于指向 Dept 类型的对象。deptno 数据成员被 Employee 类的三个方法使用。第一个方法 putDeptPtr 将指向 Dept 类型的参数赋值给 Employee 对象的 deptno 数据成员。这个简单的赋值建立了组合关系的初始出现。Employee 类的第二个方法 getDeptPtr 仅将该指针的值作为程序内部的数值检索出来。第三个方法 showDeptCode 符号化地使用 deptno 指针来访问 Dept 类对象的 getCode 方法。

在程序的 main 中，最初实例化了两个对象：一个 Dept 对象 A 和一个 Employee 对象 D。在两个对象的非指针数据成员被填充后，通过调用 putDeptPtr 方法创建了两者之间组合关系的一个实例。随后，实例化 Dept 对象 C，并再次调用 putDeptPtr 方法以更改组合关系的实例，使对象 D 引用对象 C。在未来的某个时刻，程序也可以通过使用实际参数值 NULL 调用 putDeptPtr 方法来断开组合关系。

```
#include <iostream>
using namespace std;
class Dept {
private:
int deptcode;
public:
void putCode (int x) { deptcode = x ; }
int getCode () { return deptcode; }
};
```

```
class Employee {
private:
int idno;
Dept* deptno;
public:
void putIdno (int y) { idno = y; }
int getIdno () { return idno; }
void putDeptPtr (Dept* a) { deptno = a; }
Dept* getDeptPtr () { return deptno; }
int showDeptCode () { return deptno->getCode(); }
};
```

```
int main ()
{
int a = 12345, b = 67, c = 89;
Dept A; // Instantiate referenced object
A.putCode (b);
cout << "For Dept A, code = " << A.getCode () << endl;
Employee D; // Instantiate referencing object
D.putIdno (a);
D.putDeptPtr (&A); // Create reference from object D to object A
cout << "Address of Dept A object is " << D.getDeptPtr() << endl;
cout << "For Employee " << D.getIdno() << " the Dept is " << D.showDeptCode() << endl;
cout << "Address of Employee object is " << &D << endl;
Dept C; // Instantiate new Referenced object
C.putCode (c);
cout << "For Dept object C, code = " << C.getCode () << endl;
D.putDeptPtr (&C); // Update object D's reference to point to object C
cout << "Address of Dept C object is " << D.getDeptPtr() << endl;
cout << "For Employee " << D.getIdno() << " the Dept is now "
<< D.showDeptCode() << endl;
cout << "Program terminating" << endl;
return 0;
}
```

正如我们所见，C++ 中运算符的用法非常灵活。C++ 运算符包括 new 运算符，它可以用作函数或方法的参数。这种用法很方便，允许仅为函数或方法的使用而声明对象，但可能不是为调用或调用它的函数或方法而声明。许多高级教材和文章经常推荐这种用法。但是，如果使用不当，可能会导致内存泄漏。下面是一个示例。

在调用 putDeptPtr 方法时，我们可以决定提供 new 运算符作为参数，而不是提供调用者地址空间中对象的引用。例如，让我们来看上面的 putDeptPtr 方法调用。

```
D.putDeptPtr (new Dept);
```

此调用将提供一个新创建的 Dept 对象，该对象未分配给调用者中的任何指针变量。该对象仅为被调用方法所知。原始完整方法定义如下所示。

```
void putDeptPtr (Dept* a) { deptno = a; }
```

由 new 运算符返回的堆内存地址将传递给该方法。但是，它不会与调用代码共享。

这里存在两个问题。首先，new 运算符可能不成功。因此，在执行赋值之前，需要测试参数 a 的内容是否为有效引用。至少，应按如下所示扩展方法的范围。

```
void putDeptPtr (Dept* a)
{ if (a != NULL) deptno = a; }
```

此外，如果堆内存分配失败，方法的范围可能需要扩展以向调用程序返回状态值。

第二个问题是，如果新分配的对象没有得到妥善管理，可能会发生内存泄漏。尽管该对象作为调用函数或方法的参数在调用程序中创建，但它仅为该函数或方法所知，其中从 new 运算符返回的指针值被传递给一个指针变量并赋值给另一个变量。如果未进行该赋值，并且函数或方法已终止，则该对象不会被析构，因为它在函数或方法的作用域开始之前就已存在。因此，必须在函数或方法中以两种方式之一对该对象进行处理：要么在函数或方法的作用域内使用 delete 运算符删除该对象，要么将对该对象的引用返回给调用代码，以便它可以决定如何处置该对象。

这两个问题可以在一段代码中得到解决。为此，我们将 return 语句插入到函数或方法的作用域中，从而将 putDeptPtr 方法的代码重写为将堆内存的指针返回给调用者。这样一来，调用者现在知道了分配情况，可以对其进行测试，并可以根据自己的逻辑访问该堆内存或将其删除。重写后的 putDeptPtr 方法如下所示。

```
Dept* putDeptPtr (Dept* a)
    { if (a != NULL) deptno = a;
    return a; }
```

在此方法中，**指针**参数的赋值已作用于对象的一个数据成员，因此堆内存的引用已被保留。然而，如果未将**指针**变量赋值给数据成员，并且未将其返回给调用者，则会发生内存泄漏，因为已分配堆内存的引用将丢失。

## B.3 设计基础程序

尽管本书的主要目的是教授 C++ 编程语言的用法，但本书的一大副产品必须是让学生建立一套技能库，使他们能够用 C++ 编写单独的小型计算机程序。计算机程序是一组有组织的指令，告诉计算机如何执行或完成特定任务。在所有情况下，此类任务在某种程度上都是可量化的。

所有问题陈述都告诉我们程序将处理什么数据以及程序将对数据采取什么操作。对问题陈述的分析分为两个主要领域：（1）对其数据的分析和（2）对其可执行过程的分析。数据分析排在首位，因为它直接来源于用户预期输入到运行程序中的输入以及用户预期从程序中看到的输出。这些是可见的，或“外部”数据。此后，程序设计师将开发“内部”数据，以支持程序的处理。同样，可执行过程的分析始于识别外部可见的过程，然后继续开发支持它们的内部过程。这样一来，数据分析和过程分析就积极地同步进行。然而，数据分析最初开始是因为数据及其管理才是程序所关注的。

有两个基本范式适用于计算机程序的组织。第一个是程序应由开头、中间和结尾组成。第二个是程序将遵循或模拟人类为解决可量化问题而发明的某些自然过程、过程或算法。下面将简要讨论这两个范式。

### B.3.1 开头、中间和结尾

以某种方式，所有计算机程序都有开头、中间和结尾。此外，我们将发现程序中的子作用域以及由其他程序调用的程序化函数也都具有相同的一般组织。这三个阶段是所有计算机程序、函数和方法的共同点，无论它们多么简单或复杂。

程序的开头由变量的定义及其初始值的规范组成。例如，如果程序要对一组数字求和，程序员首先要做的事情之一是声明一个变量来维护运行总和，并将该总和初始化为零。将总和初始化为零可能是初学者会忽略的事情，因为当我们手动将一列数字相加时，默认会进行此操作。同样，乘积应初始化为 1。此外，程序应声明一个变量用于接受输入到程序中的数字。

