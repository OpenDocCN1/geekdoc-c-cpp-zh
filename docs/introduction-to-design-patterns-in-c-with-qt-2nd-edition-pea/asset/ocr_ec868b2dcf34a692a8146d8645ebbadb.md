The QStandardItemModel and QTreeWidgetItem classes are tree nodes that can be instantiated or extended. The individual objects connect in a tree-like fashion, similar to QObject children (Section 8.2) or QDomNodes (Section 15.3). In fact, these classes are implementations of the Composite pattern.

Figure 13.12 is a screenshot of the next example, which shows the objects currently in memory that compose the user interface of the application.

![](bbox=[0.29, 0.27, 0.71, 0.54])

FIGURE 13.12 ObjectBrowser Tree

The class definition for this application is shown in Example 13.21. ObjectBrowserModel is a concrete tree model extended from QAbstractItemModel. It implements all the necessary methods to provide a read-only object browser tree.

```
EXAMPLE 13.21 src/modelview/objectbrowser/ObjectBrowserModel.h

[ ... ]
#include <QAbstractItemModel>
class ObjectBrowserModel : public QAbstractItemModel {
public:
    explicit ObjectBrowserModel (QObject* rootObject);
    int columnCount ( const QModelIndex& parent = QModelIndex() ) const;
    int rowCount ( const QModelIndex& parent = QModelIndex() ) const;
    QVariant data ( const QModelIndex& index,
                    int role = Qt::DisplayRole ) const;
    QVariant headerData(int section, Qt::Orientation,
                        int role = Qt::DisplayRole) const;
};
```