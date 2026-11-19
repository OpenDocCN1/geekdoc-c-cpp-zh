![](bbox=[0.303, 0.122, 0.696, 0.283])

# FIGURE 9.12 Rows and Columns

CardTable is implemented in Example 9.7 by constructing a QLabel for each image. This implementation demonstrates some simple but useful layout techniques.

# EXAMPLE 9.7 src/layouts/boxes/cardtable.cpp

```
[ ...... ]

CardTable::CardTable(QWidget* parent)
    : QWidget(parent) {
    QHBoxLayout* row = new QHBoxLayout();
    row->addWidget(new Card("ah"));
    row->addWidget(new Card("qd"));
    row->addWidget(new Card("ks"));
    row->addWidget(new Card("8c"));

    QVBoxLayout* rows = new QVBoxLayout();
    rows->addLayout(row);

    row = new QHBoxLayout();
    row->addWidget(new Card("qa"));
    row->addWidget(new Card("js"));
    row->addWidget(new Card("td"));
    rows->addLayout(row);

    QVBoxLayout* buttons = new QVBoxLayout();
    buttons->addWidget(new QPushButton("Deal"));
    buttons->addWidget(new QPushButton("Shuffle"));
```