# 11.3 Sorted Map Example

As mentoned earlier, QMap is an associative array that maintains key sorting-order as items are added and removed. Key-based insertions and deletions are fast (log(n)), and iteration is done in key order.

QMap is a value container, but pointers are simple values, so you can use a QMap to store pointers to heap allocated QObjects. By default, however, value containers do not manage heap objects too, to avoid memory leaks, you must ensure they are deleted at the proper time. Figure 11.3 describes a class that extends a QMap to contain information about textbooks. By deriving from QMap, the entire public interface of QMap becomes part of the public interface of TextbookMap. We added only a destructor plus two convenience functions to facilitate adding and displaying Textbooks in the container. This convenience also creates some problems, as you can see next.

![](bbox=[0.335, 0.413, 0.656, 0.521])

FIGURE 11.3 TextbookMap

TextbookMap consists of <key,value> pairs with ISBN numbers as keys and Textbook pointers as values. Example 11.8 shows the class definitions.

```
EXAMPLE 11.8 src/containers/qmap/textbook.h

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
```