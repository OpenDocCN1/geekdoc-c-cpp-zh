In Example 13.5, we extended from QStyledItemDelegate. This is a concrete class that is used by default in Q List|Table|Tree Views. It provides a QLineEdit for editing QString properties, and other appropriate editors for the native style, when the type is a boolean, QDate, QTime, int, or double. The custom delegate shows the virtual methods one must override to get “stars” instead of a simple integer in the table for a custom StarRating value.

# EXAMPLE 13.5 src/models/views/playlists/stardelegate.h

```
#ifndef STARDELEGATE_H
#define STARDELEGATE_H

#include <QStyledItemDelegate>

#include <QStyleOptionViewItem>

class StarDelegate : public QStyledItemDelegate {
    Q_OBJECT

public:
    typedef QStyledItemDelegate SUPER;
    StarDelegate(QObject* parent=0) : SUPER(parent) {};
    QWidget* createEditor(QWidget* parent,
                          const QStyleOptionViewItem& option,
                          const QModelIndex& index) const;

    void paint(QPainter* painter,
               const QStyleOptionViewItem& option,
               const QModelIndex& index) const;

    void setEditorData(QWidget* editor,
                       const QModelIndex& index) const;

    void setModelData(QWidget* editor,
                      QAbstractItemModel* model,
                      const QModelIndex& index) const;
};

#endif // STARDELEGATE_H
```

Delegates give full control over how the item in a view appears when displayed, via the paint() method, overridden in Example 13.6.