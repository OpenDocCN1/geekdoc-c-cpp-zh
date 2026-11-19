
- Standard Library style `ContainerType::iterator`
- Hand-made `while` or `for` loops that use the getters of the container
- `QDirIterator`, for iterating through entries in a directory structure

STL-style iterators behave more like pointers than do Java-style iterators. One important difference between iterators and pointers is that there is no iterator value that corresponds to the null value for pointers. For example, a function that uses pointers to search for something in a collection of items can return a null pointer if the search fails. There is no corresponding, generally recognizable iterator value to return that would indicate an unsuccessful iterator-based search.

> **The Iterator Pattern**
> 
> A class, function, or programming element that provides a generic way to access elements of a collection sequentially without being type-restricted is an implementation of the Iterator design pattern.¹ C++ iterators, Java-style iterators, and `foreach` loops are all examples of the Iterator pattern.
> 
> There are many classes in Qt that provide specialized iteration for various types of data, such as `QDirIterator`, `QSortFilterProxyModel`, `QTreeWidgetItemIterator`, and `QDomNodeList`. When an iterator is introduced, its definition must contain enough information to enable it to move from one item to the next in the container.

Section 4.2.1 demonstrates the various styles of iteration available in C++ with Qt.

## 4.2.1 QStringList and Iteration

For text processing, it is useful to work with lists of strings. A `QStringList` is actually a `QList<QString>` so you can use the `QList` public interface.² In addition, `QStringList` has some string-specific convenience functions, such as `indexOf()`, `join()`, and `replaceInStrings()`.

Converting between lists and individual strings is quite easy with Perl-like `split()` and `join()` functions. Example 4.1 demonstrates lists, iterations, `split()`, and `join()`.

¹We discuss design patterns in more detail in Section 7.4.

²In fact, `QStringList` is derived from `QList<QString>` so it inherits `QList`'s entire public interface. We discuss derivation and inheritance in (Chapter 6, "Inheritance and Polymorphism").

## EXAMPLE 4.1 src/containers/lists/lists-examples.cpp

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

- 1 Append operator 1.
- 2 Append operator 2.
- 3 Append member function.
- 4 From list to string—join with a , delimiter.
- 5 Q_ASSERTions abort the program if the condition is not satisfied.
- 6 Qt foreach loop—similar to Perl/Python and Java 1.5 style for loops.
- 7 C++ STL-style iteration.
- 8 Pointer-style dereference.
- 9 Java 1.2 style iterator.
- 10 Java iterators point between elements.

Following is the output of Example 4.1:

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

Qt tries to accommodate programmers who have various habits and styles. For example, QList::Iterator is just a typedef (alias) for QList::iterator, providing two different ways to refer to the STL-style iterator class. The QListIterator and QMutableListIterator classes provide Java-style iterators that point _between_ list elements and access particular elements with previous() and next().

## 4.2.2 QDir, QFileInfo, QDirIterator

A **directory**, sometimes called a **folder**, is a container for files. Because a directory can also contain other directories, it has a natural **tree** structure. A directory can also contain **symbolic links** (called **symlinks**) that point to other files or directories. A symlink is a reference that can be used instead of the name or path for most operations that handle files or directories.

Qt provides several platform-independent ways to traverse a directory tree. The classes QDir and QFileInfo enable you to obtain a list of the contents of a directory and then get information about each entry. Example 4.2 shows a recursive function that uses these classes to visit selected items in a directory. It can determine whether an item is a file, a directory, or a symlink and, depending on the parameter choices, process the item appropriately. The first parameter identifies the directory that is to be traversed. The second parameter determines whether the function should recursively descend into any subdirectories that it finds in the directory. The third parameter determines whether the function should process the symlinks that it finds in the directory. The main goal of this particular function is to locate mp3 files and add their paths to a list.

## EXAMPLE 4.2 src/iteration/whyteator/recurseadddir.cpp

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

## 1 Nonreusable part

The application listed in Example 4.3 reuses QDirIterator to accomplish the same thing with fewer lines of code.

## EXAMPLE 4.3 src/iteration/diriterator/diriterator.cpp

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

There is an important difference between the two applications. In Example 4.2, the call to the project-specific function, addMp3File(), occurs inside the definition of the function, recursiveAddDir(), that manages the iteration, severely limiting the reusability of that function. In Example 4.3, QDirIterator manages the iteration. The call to addMp3File() occurs in the client code for QDirIterator (main()) and, thus, can have no effect on the reusability of that class. Using the iterator pattern in appropriate places can make your code much simpler and easier to reuse.

## 4.3 Relationships

When there is a one-to-one or a one-to-many correspondence between objects of certain types, we use a variety of connecting lines to describe a relationship between them in a UML class diagram.

In Figure 4.1, the line connecting the classes expresses a particular relationship between them.

![](img/12fdd2321a174fc4308428425c32fe0d_159_0.png)

FIGURE 4.1 One-to-Many Relationship

In the context described by this diagram, there can be many Person instances working for exactly one Employer. This can be denoted by the multiplicity specifier at each end of the relationship: 1 at the Employer end, and * at the Person end. The * takes on its regular expression definition, of “0 or more” (Section 14.3).

Revisiting Figure 2.6, another set of relationships is revealed when you look at the company from the Employer’s viewpoint. Figure 4.2 shows three kinds of relationships.
