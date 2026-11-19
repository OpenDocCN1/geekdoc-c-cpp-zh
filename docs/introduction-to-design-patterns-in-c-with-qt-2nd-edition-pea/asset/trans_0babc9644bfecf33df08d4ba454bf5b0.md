

## 示例 8.6 src/libs/tests/assert/testassertequals.cpp

```cpp
[ . . . ]
void TestAssertEquals::test() {
    qDebug() << "Testing bools";
    bool boolvalue = true;
    QVERIFY(1);
    QVERIFY(true);
    QVERIFY(boolvalue);
    qDebug() << QString("We are in file: %1 Line: %2").
    arg(__FILE__).arg(__LINE__);
    QCOMPARE(boolvalue, true);
}
```

- 1 对布尔值测试 EQUALS。

## 示例 8.7 src/libs/tests/assert/testassertequals.cpp

```cpp
[ . . . ]
    qDebug() << "Testing QStrings";
    QString string1 = "apples";
    QString string2 = "oranges";
    QString string3 = "apples";
    QCOMPARE("apples", "apples");
    QCOMPARE(string1, QString("apples"));
    QCOMPARE(QString("oranges"), string2);
    QCOMPARE(string1, string3);
    QVERIFY(string2 != string3);
```

- 1 对字符串值测试 EQUALS。
- 2 测试与 QStrings 的 char* 比较。

示例 8.8 涉及 qDate 和 QVariant 表达式。通常，test() 函数会在第一个失败处停止，当 QVERIFY(condition) 遇到假条件或 QCOMPARE(actual, expected) 遇到实际值与预期值不匹配时会发生这种情况。因此，我们在示例 8.8 中故意包含了一个 QCOMPARE() 失败。为了使测试能够继续，我们在故意失败之前加上了 QEXPECT_FAIL() 宏。

## 示例 8.8 src/libs/tests/assert/testassertequals.cpp

```cpp
[ . . . ]

qDebug() << "Testing QDates";
QString datestr("2010-11-21");
QDate dateobj = QDate::fromString(datestr, Qt::ISODate);
QVERIFY(dateobj.isValid());
QVariant variant(dateobj);
QString message(QString("comparing datestr: %1 dateobj: %2 variant: %3")
.arg(datestr).arg(dateobj.toString()).arg(variant.toString()));
qDebug() << message;
QCOMPARE(variant, QVariant(dateobj));
QCOMPARE(QVariant(dateobj), variant);
QCOMPARE(variant.toString(), datestr);
QCOMPARE(datestr, variant.toString());
QEXPECT_FAIL("", "Keep going!", Continue);
QCOMPARE(datestr, dateobj.toString());
```

- 1 将 QDates 与 QVariants 进行比较
- 2 带字符串的 QVariants
- 3 QDates 和 QStrings

示例 8.9 涉及包含 int、long 和 double 项目的表达式。我们在示例 8.9 中插入了两个 QVERIFY() 失败。我们在第一个失败前加上 QEXPECT_FAIL() 宏。我们允许第二个失败停止测试。请注意函数定义下方的 QTEST_MAIN 宏，它会生成适当 main() 函数的代码。

## 示例 8.9 src/libs/tests/assert/testassertequals.cpp

```cpp
[ . . . ]

qDebug() << "Testing ints and doubles";
int i = 4;
QCOMPARE(4, i);
uint u(LONG_MAX + 1), v(u / 2);
QCOMPARE(u, v * 2);
double d(2. / 3.), e(d / 2);
QVERIFY(d == e);
QVERIFY(d == e * 2);
double f(1. / 3.);
QEXPECT_FAIL("", "Keep going!", Continue);
QVERIFY(f * 3 == 2);
qDebug() << "Testing pointers";
void *nullpointer = 0;
void *nonnullpointer = &d;
QVERIFY(nullpointer == 0);
qDebug() << "There is one more item left in the test.";
QVERIFY(nonnullpointer != 0);
}

// Generate a main program
QTEST_MAIN(TestAssertEquals)
```

### 1 整数测试

示例 8.10 显示了此测试的输出。请注意，您看不到最后一条 qDebug() 消息的输出。

```text
EXAMPLE 8.10 src/libs/tests/assert/testassert.txt
************* Start testing of TestAssertEquals *************
Config: Using QTest library 4.6.2, Qt 4.6.2
PASS   : TestAssertEquals::initTestCase()
QDEBUG : TestAssertEquals::test() Testing bools
QDEBUG : TestAssertEquals::test() "We are in file: testassertequals.cpp, Line: 15"
QDEBUG : TestAssertEquals::test() Testing QStrings
QDEBUG : TestAssertEquals::test() Testing QDates
QDEBUG : TestAssertEquals::test() "Comparing datestr: 2010-11-21 dateobj: Sun Nov 21 2010 variant: 2010-11-21"
XPASS  : TestAssertEquals::test() Keep going!
    Loc: [testassertequals.cpp(46)]
QDEBUG : TestAssertEquals::test() Testing ints and doubles
XFAIL  : TestAssertEquals::test() Keep going!
    Loc: [testassertequals.cpp(59)]
QDEBUG : TestAssertEquals::test() Testing pointers
FAIL!  : TestAssertEquals::test() 'nullpointer != 0' returned FALSE.
    Loc: [testassertequals.cpp(63)]
PASS   : TestAssertEquals::cleanupTestCase()
Totals: 2 passed, 1 failed, 0 skipped
************* Finished testing of TestAssertEquals *************
```

## 8.8 练习：QObject、QApplication、信号和槽

- 1. 重写第 4.4 节中的 `Contact` 和 `ContactList`，使它们都继承自 `QObject`。
  当要将 `Contact` 添加到 `ContactList` 时，将 `Contact` 设为 `ContactList` 的子对象。
- 2. 将你为练习编写的客户端代码移植到使用 `Contact` 和 `ContactList` 的新版本。

## 8.9 复习问题

- 1. 当 `QObject` A 是 `QObject` B 的父对象时，是什么意思？
- 2. 哪些 `QObject` 不需要父对象？
- 3. 当 `QObject` 被重新设置父对象时会发生什么？
- 4. 为什么 `QObject` 的拷贝构造函数不是公有的？
- 5. 什么是组合模式？
- 6. `QObject` 如何既可以是组合又可以是组件？
- 7. 如何访问 `QObject` 的子对象？
- 8. 什么是事件循环？如何启动它？
- 9. 什么是信号？如何调用信号？
- 10. 什么是槽？如何调用槽？
- 11. 信号和槽如何连接？
- 12. 当多个信号连接到同一个槽时，如何确定发出信号的 `QObject`？
- 13. 信息如何从一个对象传输到另一个对象？
- 14. 从 `QObject` 多次派生类可能会引起问题。这可能会如何意外发生？
- 15. 值类型和对象类型有什么区别？请举例。

## 小部件和设计器

本章概述了 Qt 库中称为 **小部件** 的图形用户界面（GUI）构建块，并包含一些关于如何使用它们的简单示例。我们使用 QtCreator 和 Designer 来探索小部件及其特性，并将窗体与用户代码集成。

**小部件** 是派生自 `QWidget` 类并在屏幕上具有可视表示的对象。`QWidget` 的结构来源如图 9.1 所示。

![](img/12fdd2321a174fc4308428425c32fe0d_313_0.png)

图 9.1 QWidget 的继承体系

`QWidget` 是一个使用多重继承（第 22.3 节）的类。`QWidget` 是一个 `QObject`，因此可以有父对象、信号、槽和托管子对象。`QWidget` 是一个 `QPaintDevice`，即所有可以在屏幕上“绘制”的对象的基类。

QWidgets 以有趣的方式与它们的子对象交互。没有父对象的小部件称为 **窗口**。如果一个小部件是另一个小部件的父对象，则子小部件的边界完全位于父对象的边界内。¹ 包含的子小部件根据布局规则显示（本章后面第 9.6 节）。

`QWidget` 可以通过响应窗口系统中各种实体（例如鼠标、键盘、定时器、其他进程等）的消息来处理事件。它可以在屏幕上绘制自己的矩形图像。它可以以尊重屏幕上当前其他内容的方式将其自身从屏幕上移除。

典型的桌面 GUI 应用程序可以包含许多（数百个并不罕见）不同的 QWidget 派生对象，根据父子关系部署，并按照适用布局的规范排列。

`QWidget` 被认为是所有 GUI 类中最简单的，因为它呈现为一个空框。然而，该类本身相当复杂，包含数百个函数。当你重用 `QWidget` 及其子类时，你站在巨人的肩膀上，因为每个 `QWidget` 都是建立在 Qt 代码层之上的，而这些代码层又建立在不同的原生小部件库层之上，具体取决于你的平台（Linux 上的 X11、MacOS 上的 Cocoa 和 Windows 上的 Win32）。

## 9.1 小部件类别

Qt 小部件可以以多种方式分类，以便更容易找到你可能会使用的类。更复杂的小部件可能跨越多个类别。本节简要概述了你在开始 GUI 编程时可能会使用的一些类。

基本小部件有四类。图 9.2 显示了“Windows 风格”的按钮小部件。

![](img/12fdd2321a174fc4308428425c32fe0d_314_0.png)

图 9.2 按钮

> 此规则存在一些例外。例如，浮动的 QDockWidget 或 QDialog 可以位于父小部件边界之外，但仍然位于其“前面”。第 10.2 节讨论了 QDocWidgets。

