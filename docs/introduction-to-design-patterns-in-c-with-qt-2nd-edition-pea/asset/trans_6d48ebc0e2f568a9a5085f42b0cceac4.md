

- 标准库风格 `ContainerType::iterator`
- 使用容器 getter 的手写 `while` 或 `for` 循环
- `QDirIterator`，用于遍历目录结构中的条目

STL 风格的迭代器比 Java 风格的迭代器更像指针。迭代器与指针之间的一个重要区别是，不存在与指针的空值对应的迭代器值。例如，使用指针在项目集合中搜索某物的函数，如果搜索失败，可以返回空指针。没有相应的、普遍可识别的迭代器值可供返回，以指示基于迭代器的搜索不成功。

> **迭代器模式**
> 
> 提供一种不受类型限制的、按顺序访问集合元素的通用方式的类、函数或编程元素，是迭代器设计模式的一种实现。¹ C++ 迭代器、Java 风格的迭代器和 `foreach` 循环都是迭代器模式的示例。
> 
> Qt 中有许多类为各种类型的数据提供专门的迭代，例如 `QDirIterator`、`QSortFilterProxyModel`、`QTreeWidgetItemIterator` 和 `QDomNodeList`。当引入迭代器时，其定义必须包含足够的信息，以使其能够在容器中从一个项目移动到下一个项目。

第 4.2.1 节演示了 C++ 与 Qt 中可用的各种迭代样式。

## 4.2.1 QStringList 和迭代

对于文本处理，使用字符串列表很有用。`QStringList` 实际上是 `QList<QString>`，因此你可以使用 `QList` 的公共接口。² 此外，`QStringList` 还有一些针对字符串的便捷函数，例如 `indexOf()`、`join()` 和 `replaceInStrings()`。

使用类似 Perl 的 `split()` 和 `join()` 函数，在列表和单个字符串之间转换非常容易。示例 4.1 演示了列表、迭代、`split()` 和 `join()`。

¹我们将在第 7.4 节中更详细地讨论设计模式。

²实际上，`QStringList` 派生自 `QList<QString>`，因此它继承了 `QList` 的整个公共接口。我们将在第 6 章“继承和多态”中讨论派生和继承。

## 示例 4.1 src/containers/lists/lists-examples.cpp

```
#include <QStringList>
#include <QDebug>

/* Some simple examples using QStringList, split, and join */

int main() {
    QString winter = "December, January, February";
    QString spring = "March, April, May";
    QString summer = "June, July, August";
    QString fall = "September, October, November";

    QStringList list;
    list << winter;
    list += spring;
    list.append(summer);
    list << fall;

    qDebug() << "The Spring months are: " << list[1];

    QString allmonths = list.join(", ");
    qDebug() << allmonths;

    QStringList list2 = allmonths.split(", ");
    /* Split is the opposite of join. Each month will have its own element. */
    Q_ASSERT(list2.size() == 12);

    foreach (const QString &str, list) {
        qDebug() << QString("[ %1 ]").arg(str);
    }

    for (QStringList::iterator it = list.begin();
         it != list.end(); ++it) {
        QString current = *it;
        qDebug() << "*[" << current << "]";
    }

    QListIterator<QString> itr(list2);
    while (itr.hasNext()) {
        QString current = itr.next();
        qDebug() << "[" << current << "]";
    }
    return 0;
}
```

- 1 追加运算符 1。
- 2 追加运算符 2。
- 3 追加成员函数。
- 4 从列表到字符串——用逗号分隔符连接。
- 5 如果条件不满足，Q_ASSERTions 将中止程序。
- 6 Qt foreach 循环——类似于 Perl/Python 和 Java 1.5 风格的 for 循环。
- 7 C++ STL 风格的迭代。
- 8 指针风格的解引用。
- 9 Java 1.2 风格的迭代器。
- 10 Java 迭代器指向元素之间。

以下是示例 4.1 的输出：

```
src/containers/lists/./lists
The Spring months are: "March, April, May"
"December, January, February, March, April, May, June, July, August, September,
October, November"
" [December, January, February] "
" [March, April, May] "
" [June, July, August] "
" [September, October, November] "
[ [ "December, January, February" ] ]
[ [ "March, April, May" ] ]
[ [ "June, July, August" ] ]
[ [ "September, October, November" ] ]
{ "December" }
{ "January" }
{ "February" }
{ "March" }
{ "April" }
{ "May" }
{ "June" }
{ "July" }
{ "August" }
{ "September" }
{ "October" }
{ "November" }
/src/containers/lists>
```

Qt 试图适应有各种习惯和风格的程序员。例如，QList::Iterator 只是 QList::iterator 的 typedef（别名），提供了两种引用 STL 风格迭代器类的不同方式。QListIterator 和 QMutableListIterator 类提供 Java 风格的迭代器，它们指向列表元素 _之间_，并使用 previous() 和 next() 访问特定元素。

## 4.2.2 QDir、QFileInfo、QDirIterator

**目录**，有时也称为**文件夹**，是文件的容器。因为目录还可以包含其他目录，所以它具有自然的**树**结构。目录还可以包含**符号链接**（称为**软链接**），它们指向其他文件或目录。软链接是一种引用，可用于大多数处理文件或目录的操作，以替代名称或路径。

Qt 提供了几种与平台无关的遍历目录树的方式。QDir 和 QFileInfo 类使你能够获取目录内容列表，然后获取每个条目的信息。示例 4.2 显示了一个递归函数，它使用这些类来访问目录中选定的项目。它可以确定某个项目是文件、目录还是软链接，并根据参数选择适当地处理该项目。第一个参数标识要遍历的目录。第二个参数确定函数是否应该递归进入其在目录中找到的任何子目录。第三个参数确定函数是否应该处理其在目录中找到的软链接。此特定函数的主要目标是定位 mp3 文件并将其路径添加到列表中。

## 示例 4.2 src/iteration/whyteator/recurseadddir.cpp

```
[ ... ]
void recursiveAddDir(QDir d, bool recursive=true, bool symlinks=false ) {
    d.setSorting( QDir::Name );
    QDir::Filters df = QDir::Files | QDir::NoDotAndDotDot;
    if (recursive) df |= QDir::Dirs;
    if (not symlinks) df |= QDir::NoSymLinks;
    QStringList qsl = d.entryList(df, QDir::Name | QDir::DirsFirst);
    foreach (const QString &entry, qsl) {
        QFileInfo finfo(d, entry);
        if (finfo.isDir()) {
            QDir sd(finfo.absoluteFilePath());
            recursiveAddDir(sd);
        } else if (finfo.completeSuffix()=="mp3")
            addMp3File(finfo.absoluteFilePath());
    }
}
{ ... }
```

## 1 非可重用部分

示例 4.3 中列出的应用程序重用 QDirIterator，用更少的代码行完成相同的事情。

## 示例 4.3 src/iteration/diriterator/diriterator.cpp

```
[ ... ]
int main(int argc, char *argv[]) {
    QCoreApplication app(argc, argv);
    QDir dir = QDir::current();
    if (app.arguments().size() > 1) {
        dir = app.arguments()[1];
    }
    if (!dir.exists()) {
        cerr << dir.path() << " does not exist!" << endl;
        usage();
        return -1;
    }
    QDirIterator qdi(dir.absolutePath(),
        QStringList() << "*.mp3",
        QDir::NoSymLinks | QDir::Files,
        QDirIterator::Subdirectories );
    while (qdi.hasNext()) {
        addMp3File(qdi.next());
    }
}
{ ... }
```

这两个应用程序之间有一个重要区别。在示例 4.2 中，对特定于项目的函数 addMp3File() 的调用发生在管理迭代的函数 recursiveAddDir() 的定义内部，严重限制了该函数的可重用性。在示例 4.3 中，QDirIterator 管理迭代。对 addMp3File() 的调用发生在 QDirIterator 的客户端代码（main()）中，因此不会对该类的可重用性产生任何影响。在适当的位置使用迭代器模式可以使你的代码更简单、更易于重用。

## 4.3 关系

当某些类型的对象之间存在一对一或一对多的对应关系时，我们使用各种连接线在 UML 类图中描述它们之间的关系。

在图 4.1 中，连接类的线表达了它们之间的特定关系。

![](img/12fdd2321a174fc4308428425c32fe0d_159_0.png)

图 4.1 一对多关系

在此图描述的上下文中，可以有多个 Person 实例为正好一个 Employer 工作。这可以通过关系两端的多重性说明符来表示：Employer 端为 1，Person 端为 *。* 采用其正则表达式定义，“0 或多个”（第 14.3 节）。

重新审视图 2.6，当你从雇主的角度看待公司时，会揭示另一组关系。图 4.2 显示了三种关系。

