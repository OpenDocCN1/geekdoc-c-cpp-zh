

以下是一些提示：

- CardDeck 构造函数按方便的顺序生成一副完整的牌。
- CardDeck::deal(int k) 应该使用 <cstdlib> 中的 random() 函数从牌组中选取 k 个 Card 对象（每次选取后从牌组中移除该对象）来填充 CardHand 对象。
- 使用系统时钟初始化 random() 函数，以便每次运行应用程序时结果都不同。语法是 `srand(time(0));`
- 使用桥牌游戏规则评估手牌：A = 4，K = 3，Q = 2，J = 1；所有其他牌的值为零。你可以使用此公式计算 getValue() 函数的返回值。
- 示例 6.29 是一段客户端代码，你可以从中开始，用于测试你的类。

### 示例 6.29 src/cardgame/datastructure/cardgame-client.cpp

```
[ . . . ]
#include "carddeck.h"
#include <QTextStream>
#include <QtGui>
int main(int argc, char* argv[]) {
    QApplication app(argc, argv);
    QTextStream cout(stdout);
    CardDeck deck;
    CardHand hand;
    int handSize, playerScore, progScore;
    cout << "How many cards in a hand? " << flush;
    handSize = QInputDialog::getInt(0, QString("getInt()"),
    QString("How many cards in a hand?"), 1, 5);
    QMessageBox::StandardButton sb;
    do {
    hand = deck.deal(handSize);
    cout << "Here is your hand: " << endl;
    cout << hand.toString() << endl;
    playerScore = hand.getValue();
    cout << QString("Your score is: %1 points.")
    .arg(playerScore) << endl;

// Now a hand for the dealer:
hand = deck.deal(handSize);
progScore = hand.getValue();
cout << "Here is my hand." << endl;
cout << hand.toString() << endl;
cout << QString("My score is: %1 points.")
.arg(progScore) << endl;
cout << QString("%1 win!!")
.arg(playerScore > progScore ? "You" : "") << endl;
sb = QMessageBox::question(0, QString("QMessageBox::question()"),
QString("Another hand?"), QMessageBox::Yes | QMessageBox::No);
} while (sb == QMessageBox::Yes);
}
```

## 6.10 指针容器

在第 1.15.1 节中，你了解到所有指针的大小都相同（都很小）。这就是你应该优先使用指针容器而非对象容器的原因之一。在本书的其余部分中，你将使用的许多类都是继承树的成员——尤其是用于 GUI 编程的类。正如你在本章的几个示例中看到的，基类指针可以保存派生对象的地址。因此，基类指针容器可以保存任何派生对象的地址。多态性随后使得可以通过这些指针在运行时调用适当的函数。要使用多态性，基类中必须为你可能想要调用的每个函数提供原型——即使它无法在基类中定义。这就是为什么有时需要纯虚函数的原因。基类提供了可以与具体派生对象协同工作的接口。

指针容器需要谨慎的销毁过程以避免内存泄漏。此外，对指针的访问和维护必须受到仔细控制，以免尝试解引用空指针或未定义指针。这并不像听起来那么困难。

- 当你向容器中添加指针时，请确保立即对其进行初始化。如果无法做到，则应将其赋值为 0。
- 当某个单独的指针不再需要时，将其移除并删除。如果出于某种原因不方便立即移除，则已删除的指针应重新赋值或设置为 0。
- 当需要销毁 Qt 指针容器时，调用 `qDeleteAll()`。
- `qDeleteAll()` 是一个通用算法，适用于所有 Qt 容器类。
- 每个特定的 Qt 容器类都有自己的 `clear()` 成员函数。

## 副本，副本，副本

使用指针会引发另一个重要问题，在使用指针容器时这一问题会被放大。请始终牢记，如果允许包含指针的对象被复制，可能会发生不好的事情。一种几乎可以保证导致灾难的做法是让编译器提供拷贝构造函数和拷贝赋值运算符，两者都只是简单地复制宿主对象的指针。采用这种方法，如果将指针容器（或带有指针成员的对象）作为值参数传递给函数调用，函数会创建该对象的一个局部副本，该副本在函数返回时会被销毁。假设析构函数正确删除了指针，那么原始对象将包含一个或多个指向已删除内存的指针，从而导致臭名昭著地难以追踪的那种内存损坏。

避免该问题的一种方法是确保拷贝构造函数和拷贝赋值运算符各自对宿主对象进行深拷贝；也就是说，新副本中的指针指向新内存，该内存包含宿主对象指针所寻址数据的精确副本。不幸的是，这种方法在系统资源方面可能代价高昂，通常被避免。第 11.5 节讨论了一种更高效的方法，该方法使用 *资源共享*。

前面提到的 `QObject` 类（可以拥有一个指针容器）通过拥有私有拷贝构造函数和私有拷贝赋值运算符来处理此问题，因此任何复制尝试都会导致编译错误。

在第 8 章及后续章节中，你将有多次机会使用各种类型指针的容器。在那里，你将使用 `QObject` 指针容器，它可以保存大量各种对象的地址，包括你将用于图形用户界面 (GUI) 的所有“小部件”。在第 9 章“小部件和设计器”中，当你使用多种不同类型的小部件和布局（它们都是 QObject）编写 GUI 程序时，基类指针容器起着至关重要的作用。

## 扩展示例：一个简单的图书馆

出于本示例的目的，我们将图书馆视为各种参考资料的集合。首先，我们定义类来实现一个简化的图书馆，如缩写的 UML 模型图 6.8 所示。

![](img/12fdd2321a174fc4308428425c32fe0d_242_0.png)

### 图 6.8 参考图书馆 UML 图

基类定义如示例 6.30 所示。由于所有构造函数都是 protected，客户端代码无法构造 RefItem 对象。因此，RefItem 是一个抽象基类。

### 示例 6.30 src/pointer-container/library.h

```
[ . . . ]

class RefItem {
public:
	virtual ~RefItem();
	QString getItemType() const;
	QString getISBN() const;
QString getTitle() const;
int getNumberOfCopies() const;
virtual QString toString(QString sep="::") const;
void setNumberOfCopies(int newVal);
protected:
RefItem(QString type, QString isbn, QString title, int numCopies=1);
RefItem(QStringList& proplist);
private:
QString m_Type, m_ISBN, m_Title;
int m_NumberOfCopies;
};
```

示例 6.31 显示了几个派生类定义。基类和每个派生类都有一个接受单个 QStringList 引用参数的构造函数。这大大简化并便于从文件读取数据或从用户处获取信息时创建对象。RefCategory 是在 ReferenceBook 中公开定义的枚举类型，旨在枚举文学、音乐、数学、科学、艺术、建筑等类别。这些类中都没有输入/输出 (I/O) 操作。对于本示例，所有 I/O 都由客户端代码处理，改进工作留给你作为练习。

### 示例 6.31 src/pointer-container/library.h

```
[ ... . . . ]

class Book : public RefItem {
public:
Book(QString type, QString isbn, QString title, QString author,
QString pub, int year, int numCopies=1);
Book(QStringList& proplist);
virtual QString toString(QString sep="::") const;
QString getAuthor() const;
QString getPublisher() const;
int getCopyrightYear() const;
private:
QString m_Author, m_Publisher;
int m_CopyrightYear;
};

class ReferenceBook : public Book {
public:
enum RefCategory {NONE = -1, Art, Architecture, ComputerScience, Literature,
Math, Music, Science};
```

