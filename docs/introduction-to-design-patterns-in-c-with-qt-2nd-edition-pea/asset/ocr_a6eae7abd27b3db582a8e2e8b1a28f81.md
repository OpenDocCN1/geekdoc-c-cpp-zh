Widgets are added to QLayouts using the addWidget() function. When a widget is added to a layout, it becomes the child of the widget that owns the layout. A widget can never be the child of a layout.

Layouts are not widgets and have no visual representation. Qt supplies an abstract base class named QLayout plus several QLayout subclasses: QBoxLayout (particularized to QHBoxLayout and QVBoxLayout), QGridLayout, and QStackedLayout. Each of the layout types has an appropriate set of functions to control the spacing, sizing, alignment, and access to its widgets.

For its geometry management to work, each QLayout object must have a parent that is either a QWidget or another QLayout. The parent of a QLayout can be specified when the layout is constructed by passing the constructor a pointer to the parent widget or layout. It is also possible to construct a QLayout without specifying its parent, in which case you can call QWidget::addLayout() at some later time.

Layouts can have child layouts. Layouts can be added as sublayouts to another by calling addLayout(). The exact signature depends on the kind of layout used. If the parent of a layout is a widget, that widget cannot be the parent of any other layout.

The CardTable class defined in Example 9.6 reuses libcards2, for easy access to QImages of playing cards (see Section 9.5). Constructing a CardTable object puts Figure 9.12 on the screen.

# EXAMPLE 9.6 src/layouts/boxes/cardtable.h

```
#ifndef CARDTABLE_H
#define CARDTABLE_H
#include <qcards.h>
#include <QWidget>

class CardTable : public QWidget {
public:
    explicit CardTable(QWidget* parent=0);
private:
    CardPics m_deck;
};

#endif // #ifndef CARDTABLE_H
```