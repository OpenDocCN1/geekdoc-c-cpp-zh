```
QAction* studyWithYoda;
QAction* studyWithEmperor;
QAction* fightYoda;
QAction* fightDarthVader;
QAction* fightObiWan;
QAction* fightEmperor;

protected:
QAction* addChoice(QString name, QString text);
};
[ ... ]
```

+   1 For catching the signals
+   2 For displaying the actions as buttons

The constructor for this class sets up the menus and installs them in the QMenuBar that is already part of the base class, as you can see in Example 10.4.

# EXAMPLE 10.4 src/widgets/menus/study.cpp

```
[ ... ]

Study::Study(QWidget* parent) : QMainWindow(parent) {
    actionGroup = new QActionGroup(this);
    actionGroup->setExclusive(false);
    statusBar();

    QWidget::setWindowTitle( "To become a jedi, you wish ? " );  1

    QMenu* useMenu = new QMenu("&Use", this);
    QMenu* studyMenu = new QMenu("&Study", this);
    QMenu* fightMenu = new QMenu("&Fight", this);

    useTheForce = addChoice("useTheForce", "Use The &Force");
    useTheForce->setStatusTip("This is the start of a journey...");
    useTheForce->setEnabled(true);
    useMenu->addAction(useTheForce);  2

    [ ... ]

    studyWithObiWan = addChoice("studyWithObiWan", "&Study With Obi Wan");
    studyMenu->addAction(studyWithObiWan);
    studyWithObiWan->setStatusTip("He will certainly open doors for you...");
```