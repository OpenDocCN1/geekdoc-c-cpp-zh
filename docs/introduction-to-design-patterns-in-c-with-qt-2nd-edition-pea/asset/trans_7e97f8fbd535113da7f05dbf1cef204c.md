

```
int val;
for (val = 0; val < 4; ++val) {
    instack1.push(val);
    instack2.push(2 * val);
}
while (instack1.count()) {
    val = instack1.pop();
    qDebug() << val;
}
Stack<QString> stringstack;
stringstack.push("First on");
stringstack.push("second on");
stringstack.push("First off");
QString val2;
while (stringstack.count()) {
    val2 = stringstack.pop();
    qDebug() << val2;
}
qDebug() << "Now instack2 will self destruct.";
return 0;
}
```

运行程序时，您应该看到以下输出：

```
3 deleted
3
2 deleted
2
1 deleted
1
0 deleted
0
First off deleted
"First off"
second on deleted
"second on"
First on deleted
"First on"
Now instack2 will self destruct.
6 deleted
4 deleted
2 deleted
0 deleted
```

**注意** 因为为每个`Q_OBJECT`都需要由moc生成额外代码，且`moc`不够智能，无法知道如何为模板类生成特化，因此不允许创建同时标记为`Q_OBJECT`的类模板。

## 11.1.3 练习：泛型与模板

- 1. 将`Stack`的函数定义放在单独的文件（`stack.cpp`）中，适当修改项目文件，然后构建应用程序。解释结果。
- 2. 此应用程序有多通用（即，类`T`必须满足什么条件才能在此处使用）？
- 3. 什么限制了`Stack<T>`的大小？
- 4. 编写一个模板`Queue<T>`类和客户端代码来测试它。

## 11.2 泛型、算法与运算符

重载运算符符号使我们能够为类定义一个与基本类型一致的通用接口。许多泛型算法利用这一点，使用通用运算符来执行比较等基本功能。

### qSort

`qSort()`函数是一种使用堆排序算法实现的泛型算法。示例11.6展示了如何在两个相似但不同的容器上使用它。`qSort()`可以应用于任何包含公开定义了`operator<()`和`operator==()`函数的对象的Qt容器。原始数值类型的容器也可以使用此函数进行排序。

1 维基百科上有一篇关于堆排序的好文章（http://en.wikipedia.org/wiki/Heapsort）。

### 示例11.6 src/containers/sortlist/sortlist4.cpp

```cpp
#include <QList>
#include <QtAlgorithms> // for qSort()
#include <QStringList>
#include <QDebug>

class CaseIgnoreString : public QString {
public:
    CaseIgnoreString(const QString& other = QString())
        : QString(other) {}
    bool operator<(const QString& other) const {
        return toLower() < other.toLower();
    }
    bool operator>=(const QString& other) const {
        return toLower() == other.toLower();
    }
};

int main() {
    CaseIgnoreString s1("Apple"), s2("Bear"),
        s3("Cat"), s4("dog"), s5("Dog");

    Q_ASSERT(s4 == s5);
    Q_ASSERT(s2 < s3);
    Q_ASSERT(s3 < s4);

    QList<CaseIgnoreString> namelist;

    namelist << s5 << s1 << s3 << s4 << s2;

    qSort(namelist.begin(), namelist.end());
    int i = 0;
    foreach (const QString &str, namelist) {
        qDebug() << "QSort namelist[" << i << "] = " << str;
        ++i;
    }

    QStringList strlist;
    strlist << s5 << s1 << s3 << s4 << s2;

    qSort(strlist.begin(), strlist.end());
    qDebug() << "StringList sorted: " + strlist.join(", ");

    return 0;
}
```

- 1. 按绝对未排序的顺序插入所有项目。
- 2. 值集合保存QString，但如果添加CaseIgnoreString，则需要转换。

`operator<<()`（即来自C的左移运算符）在`QList`类中已被重载，用于向列表追加项目。

示例11.7显示了此程序的输出。

### 示例11.7 src/containers/sortlist/sortlist-output.txt

```
namelist [0] = Apple
namelist [1] = bear
namelist [2] = Cat
namelist [3] = dog
namelist [4] = Dog
StringList sorted: Apple, Cat, Dog, bear, dog
```

请注意，当CaseIgnoreString对象被添加到QStringList时，它们会进行区分大小写的排序。这是因为每个CaseIgnoreString在添加到strlist时都必须转换为QString。因此，在比较strlist的元素时，它们作为QString进行比较并按区分大小写的方式排序。

## 11.2.1 练习：泛型、算法与运算符

- 1. QStringList是一个值容器，包含具有延迟写时复制的对象。在某种意义上，它类似于指针容器，但更智能。在示例11.6中，一个CaseIgnoreString被添加到QStringList，这需要转换。这是否需要复制实际字符串数据？为什么或为什么不？
- 2. 向ContactList添加更多函数（图11.2）。

![](img/12fdd2321a174fc4308428425c32fe0d_394_0.png)

图11.2 ContactList UML

运算符`+=`和`-=`应分别调用`add()`和`remove()`。

编写一些客户端代码来测试这些函数。

## 11.3 排序映射示例

如前所述，QMap是一个关联数组，在添加和删除项目时保持键的排序顺序。基于键的插入和删除速度快（log(n)），迭代按键顺序进行。

QMap是一个值容器，但指针是简单值，因此可以使用QMap存储指向堆分配Q对象的指针。然而，默认情况下，值容器不管理堆对象，为了避免内存泄漏，您必须确保它们在适当的时候被删除。图11.3描述了一个扩展QMap以包含教科书信息的类。通过从QMap派生，QMap的整个公共接口成为TextbookMap公共接口的一部分。我们只添加了一个析构函数加上两个便捷函数，以便在容器中添加和显示教科书。这种便捷也会带来一些问题，如下所示。

![](img/12fdd2321a174fc4308428425c32fe0d_395_0.png)

图11.3 TextbookMap

TextbookMap由<键,值>对组成，ISBN号作为键，Textbook指针作为值。示例11.8显示了类定义。

### 示例11.8 src/containers/qmap/textbook.h

```cpp
#ifndef _TEXTBOOK_H_
#define _TEXTBOOK_H_

#include <QObject>
#include <QString>
#include <QMap>

class Textbook : public QObject {
    Q_OBJECT
public:
    Textbook(QString title, QString author, QString isbn, uint year);

    [ . . . . ]
private:
    uint m_YearPub;
    QString m_Title, m_Author, m_Isbn;
};

/* Managed collection of pointers */
class TextbookMap : public QMap<QString, Textbook*> {
public:
    ~TextbookMap();
    void add(Textbook* text);
    QString toString() const;

};
#endif
```

在示例11.9中，析构函数对QMap的values()使用qDeleteAll()，删除每个指针。这对于值容器管理其对象是必要的。

### 示例11.9 src/containers/qmap/qmap-example.cpp

```cpp
[ ... ]

TextbookMap::~TextbookMap() {
    qDebug() << "Destroying TextbookMap ..." << endl;
    qDeleteAll(values());
    clear();
}

void TextbookMap::add(Textbook* text) {
    insert(text->getIsbn(), text);
}

QString TextbookMap::toString() const {
    QString retval;
    QTextStream os(&retval);
    const_iterator itr = constBegin();
    for ( ; itr != constEnd(); ++itr)
        os << "[" << itr.key() << "] " << ": "
           << itr.value()->toString() << endl;
    return retval;
}
```

### 遍历映射的多种方式

遍历映射中的每个元素并获取值可以有多种方式。示例11.9使用C风格的`for`循环和STL风格的迭代器。在单核机器上，这种方法恰好相当高效。这里使用相同方法但采用`Qt foreach`循环编写，在纸上看起来不错，但在运行时，它会创建一个临时列表并需要`n(log2(n))`次树查找，因此在空间或时间上效率不高。

```cpp
void TextbookMap::showAll() const {
    foreach (QString key, keys()) {
        cout << "[" << key << "] = "
             << value(key)->toString() << endl;
    }
}
```

重要的是要理解，如示例11.10所示的客户端代码所见，当您从TextbookMap中`remove()`一个指针时，您也移除了管理该指针的责任。一旦移除它，您就有责任删除该指针！换句话说，客户端代码很容易产生内存泄漏。其他QMap成员函数（例如`QMap::erase()`和`QMap::take()`）也会出现同样的问题。您可以通过用TextbookMap版本隐藏危险的QMap函数来减轻这些特定问题，这些版本会删除和删除或重新托管不再需要的Textbook指针。另一个（或许更安全）选项是使用私有派生而不是公有派生。然后，TextbookMap公共接口将仅包含您（仔细）定义的安全公共成员函数。

### 示例11.10 src/containers/qmap/qmap-example.cpp

```cpp
int main() {
    Textbook* t1 = new Textbook("The C++ Programming Language",
                                  "Stroustrup", "0201700735", 1997);
    Textbook* t2 = new Textbook("XML in a Nutshell",
                                "Harold", "0596002920", 2002);
    Textbook* t3 = new Textbook("UML Distilled",
                                "Fowler", "0321193687", 2004);
    Textbook* t4 = new Textbook("Design Patterns", "Gamma",
                                "0201633612", 1995);
}
```

