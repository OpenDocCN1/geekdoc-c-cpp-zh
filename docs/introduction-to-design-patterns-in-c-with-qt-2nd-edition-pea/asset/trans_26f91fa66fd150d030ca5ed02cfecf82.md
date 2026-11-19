

```cpp
m_ui->m_tableView->setSelectionBehavior(QAbstractItemView::SelectRows);
m_ui->m_tableView->setSelectionMode(QAbstractItemView::NoSelection);
hv->setResizeMode(QHeaderView::ResizeToContents);
hv->setStretchLastSection(true);
m_ui->m_tableView->verticalHeader()->hide();
for (int row = 0; row < rows; ++row) {
    m_model->appendRow(createActionRow(m_actions[row]));
}
m_ui->m_tableView->setModel(m_model);
```

- 1 将 QAction 数据复制到 QStandardItem。
- 2 更多重复数据。
- 3 更多重复数据。
- 4 只读模型，不带 Qt::ItemIsEditable。
- 5 更多重复数据。
- 6 所有顶级窗口部件。
- 7 所有可找到的 QAction。
- 8 跳过动作组。
- 9 将视图连接到其模型。

QStandardItem 具有其自身属性，因此我们将每个 QAction 中的值复制到两个对应的 Item 中。在处理大型数据模型时，这种数据复制会对性能和内存产生巨大影响。其要点在于，仅仅创建模型就会带来显著开销，而我们在使用完后就会将其丢弃。

本示例不使用视图的编辑功能来更改模型中的数据。这需要编写一个代理以提供自定义编辑器窗口部件，并作为练习留给你（第 13.6 节的练习 4）。相反，当用户激活某一行时，会弹出一个对话框，如示例 13.13 所示。当对话框被接受时，QAction 的快捷键会被直接设置，完全绕过模型。下次显示此快捷键表时，模型必须从动作列表中重新生成，否则我们需要妥善处理更改。

### 示例 13.13 src/modelview/shortcutmodel-standarditem/actiontableeditor.cpp

```cpp
[ ... ]
void TableEditor::on_m_tableView_activated(const QModelIndex& idx) {
    int row = idx.row();
    QAction* action = m_actions.at(row);
    ActionEditorDialog aed(action);
    int result = aed.exec();
    if (result == QDialog::Accepted) {
        action->setShortcut(aed.keySequence());
        m_ui->m_tableView->reset();
    }
}
```

- 1. 弹出模态对话框以编辑动作的快捷键。
- 2. 这里是检查重复/歧义绑定的好地方。
- 3. 跳过模型，直接设置 QAction 属性。

## 更好的方法...

示例 13.14 是一个表格模型的示例，它通过实现 data() 和 flags()（提供对模型数据访问的纯虚方法）来扩展 QAbstractTableModel。该模型是内存中已有 QAction 列表的代理。这意味着模型中没有数据复制。

### 示例 13.14 src/libs/actioneditor/actiontablemodel.h

```cpp
[ ... ]
class ACTIONEDITOR_EXPORT ActionTableModel : public QAbstractTableModel {
    Q_OBJECT
public:
    explicit ActionTableModel(QList<QAction*> actions, QObject* parent=0);
    int rowCount(const QModelIndex& = QModelIndex()) const {
        return m_actions.size();
    }
    int columnCount(const QModelIndex& = QModelIndex()) const {
        return m_columns;
    }
    QAction* action(int row) const;
    QVariant headerData(int section, Qt::Orientation orientation,
                        int role) const;
    QVariant data(const QModelIndex& index, int role) const;
    Qt::ItemFlags flags(const QModelIndex& index) const;
    bool setData(const QModelIndex& index, const QVariant& value,
                 int role = Qt::EditRole);

protected:
    QList<QAction*> m_actions;
    int m_columns;
};
[ . . . ]
```

- 1 可选重写。
- 2 必需重写。
- 3 必需重写。
- 4 可编辑模型所必需。

示例 13.15 展示了 `data()` 的实现。请注意，对于 `QAction` 的许多不同属性，都有一个等效的 `data role`。你可以将 role（尤其是 user role）视为一列额外的数据。

### 示例 13.15 src/libs/actioneditor/actiontablemodel.cpp

```cpp
[ . . . ]
QVariant ActionTableModel::
data(const QModelIndex& index, int role) const {
    int row = index.row();
    if (row >= m_actions.size()) return QVariant();
    int col = index.column();
    if (col == columnCount()) return QVariant();
    if (role == Qt::DecorationRole)
        if (col == 0)
            return m_actions[row]->icon();
    if (role == Qt::ToolTipRole) {
        return m_actions[row]->toolTip();
    }
    if (role == Qt::StatusTipRole) {
        return m_actions[row]->statusTip();
    }
    if (role == Qt::DisplayRole) {
        if (col == 1) return m_actions[row]->shortcut();
        if (col == 2) return m_actions[row]->parent()->objectName();
        else return m_actions[row]->text();
    }
    return QVariant();
}
```

ActionTableModel 是轻量级的，因为它不创建/复制任何数据。它仅在视图请求时才将数据呈现给视图。这意味着可以在数据模型后面实现稀疏数据结构。这也意味着模型可以以惰性方式从另一个源获取数据，就像 QSqlTableModel 和 QFileSystemModel 的情况一样。

## 13.3.2 可编辑模型

对于可编辑模型，你必须重写 flags() 和 setData()。如果你希望进行原位编辑（在实际视图中），则应从 flags() 返回 Qt::ItemIsEditable。因为我们在点击某一项时仍会弹出 ActionEditorDialog，所以不需要原位编辑，因此示例 13.16 仅返回 Qt::ItemIsEnabled。

### 示例 13.16 src/libs/actioneditor/actiontablemodel.cpp

```cpp
[ ... ]
Qt::ItemFlags ActionTableModel::
flags(const QModelIndex& index) const {
    if (index.isValid()) return Qt::ItemIsEnabled;
    else return 0;
}
```

示例 13.17 展示了如何在 setData() 中在实际设置新值之前检查歧义快捷键。数据更改后，发出 dataChanged() 信号非常重要，以便可能正在显示旧数据的视图知道是时候从模型获取更新数据了。

### 示例 13.17 src/libs/actioneditor/actiontablemodel.cpp

```cpp
[ ... ]
bool ActionTableModel::
setData(const QModelIndex& index, const QVariant& value, int role) {
    if (role != Qt::EditRole) return false;
    int row = index.row();
    if ((row < 0) || (row >= m_actions.size())) return false;
    QString str = value.toString();
    QKeySequence ks(str);
    QAction* previousAction = 0;

    if (ks != QKeySequence()) foreach (QAction* act, m_actions) {
        if (act->shortcut() == ks) {
            previousAction = act;
            break;
        }
    }

    if (previousAction != 0) {
        QString error = tr("%1 is already bound to %2.").
            arg(ks.toString()).arg(previousAction->text());
        bool answer = QMessageBox::question(0, error,
            tr("%1\nRemove previous binding?").arg(error),
            QMessageBox::Yes, QMessageBox::No);
        if (answer == QMessageBox::Yes)
            previousAction->setShortcut(QKeySequence());
    }

    m_actions[row]->setShortcut(ks);
    QModelIndex changedIdx = createIndex(row, 1);
    emit dataChanged(changedIdx, changedIdx);
    return true;
}
```

- 1. 第 1 列显示快捷键。
- 2. 视图需要知道何时/更新什么所必需。

为了支持插入/删除行，有类似的信号 `rowsInserted()` 和 `rowsRemoved()`，你必须在我们对 `insertRows()` / `removeRows()` 的实现中发出它们。

更改一个或多个快捷键后，你将它们保存到 `qSettings`。示例 13.18 展示了如何跟踪需要保存的已修改 `QActions`。

### 示例 13.18 src/libs/actioneditor/actiontableeditor.cpp

```cpp
[ . . . ]

void ActionTableEditor::
on_m_tableView_activated(const QModelIndex& idx) {
    int row = idx.row();
    QAction* action = m_model->action(row);
    ActionEditorDialog aed(action);

    int result = aed.exec();
    if (result == QDialog::Accepted) {
        QKeySequence ks = aed.keySequence();
        m_model->setData(idx, ks.toString());
        m_changedActions << action;
    }
}
```

示例 13.19 展示了如何将这些快捷键保存到 QSettings，但仅在用户接受对话框时才保存。

### 示例 13.19 src/libs/actioneditor/actiontableeditor.cpp

```cpp
[ ... ]
void ActionTableEditor::accept() {
    QSettings s;
    s.beginGroup("shortcut");
    foreach (QAction* act, m_changedActions) {
        s.setValue(act->text(), act->shortcut());
    }
    s.endGroup();
    QDialog::accept();
}
```

## 13.3.3 排序和过滤

不要费心去查找图 13.10 中创建 QLineEdit、Clear 按钮或两者之间 connect 的代码。这些都在 Designer 中定义并由 uic 生成。

得益于 QSortFilterProxyModel，你可以用不到五行代码为现有模型添加排序/过滤功能。图 13.11 显示了代理如何位于视图和模型之间。

