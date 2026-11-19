```
const QModelIndex& index) const {
QString field = index.model() ->headerData(index.column(),
Qt::Horizontal).toString();
if (field == "rating") {
return new StarEditor(parent);
}
if (field == "length") {
return new TimeDisplay(parent);
}
return SUPER::createEditor(parent, option, index);
}
```

# What Is an Edit Trigger?

There are various ways to "trigger" the view into going into edit mode. On most desktop platforms, the F2 key is a "platform edit" key. On handhelds, it may be a gesture such as double-tap, or a special button. See the API documentation for QAbstractItemView::setEditTriggers (EditTriggers triggers) http://doc.qt.nokia.com/latest/qabstractitemview.html#editTriggers-prop.

When you trigger an edit request, you want to see an editor that initially has the value from the model for you to see or change. This is done by setEditorData(), as shown in Example 13.8.

# EXAMPLE 13.8 src/modelview/playlists/stardelegate.cpp

```
void StarDelegate::setEditorData(QWidget* editor,
const QModelIndex& index) const {
QVariant val = index.data(Qt::EditRole);
StarEditor* starEditor = qobject_cast<StarEditor*>(editor);
if (starEditor != 0) {
StarRating sr = qvariant_cast<StarRating>(val);
starEditor->setStarRating(sr);
return;
}
```