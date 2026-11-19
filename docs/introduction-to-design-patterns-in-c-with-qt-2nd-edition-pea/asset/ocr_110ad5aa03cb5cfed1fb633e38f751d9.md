# EXAMPLE 10.5 src/widgets/menus/study.cpp

```
[ . . . ]

// Factory function for creating QActions initialized in a uniform way
QAction* Study::addChoice(QString name, QString text) {
    QAction* retval = new QAction(text, this);
    retval->setObjectName(name);
    retval->setEnabled(false);
    retval->setCheckable(true);
    actionGroup->addAction(retval);
    return retval;
}
```

1 Add every action to a QActionGroup so we need only one signal connected to one slot.

After being created, each QAction is added to three other objects (via addAction()):

+   1. A QActionGroup, for signal handling
+   2. A QMenu, one of three possible pull-down menus in a QMenuBar
+   3. A QToolBar, where it is rendered as a button

To make this example a bit more interesting, we established some logical dependencies between the menu choices to make them consistent with the plots of the various movies. This logic is expressed in the actionEvent() function shown in Example 10.6.

# EXAMPLE 10.6 src/widgets/menus/study.cpp

```
[ . . . ]

void Study::actionEvent(QAction* act) {
    QString name = act->objectName();
    QString msg = QString();
    if (act == useTheForce ) {
        studyWithObiWan->setEnabled(true);
        fightObiWan->setEnabled(true);
        useTheDarkSide->setEnabled(true);
    }
    if (act == useTheDarkSide) {
```