

为了帮助用户做出正确的选择，每个 QAction 可以包含以下内容：

- 菜单和/或按钮上显示的文本和/或图标
- 一个加速键，或快捷键
- 一个“这是什么？”和工具提示
- 一种在可见/不可见、启用/禁用和选中/未选中之间切换操作状态的方式
- changed()、hovered()、toggled() 和 triggered() 信号

图 10.2 中的 QMainWindow 具有一个菜单栏，该菜单栏包含一个提供两个选项的菜单。

![](img/12fdd2321a174fc4308428425c32fe0d_358_0.png)

图 10.2 QMenu

示例 10.2 显示了设置该菜单栏的代码。函数 QMainWindow::menuBar() 返回指向 QMenuBar 的指针，QMenuBar 是 QMainWindow 的子项。如果菜单栏不存在，menuBar() 函数会创建并返回指向空 QMenuBar 子项的指针。

```
EXAMPLE 10.2 src/widgets/dialogs/messagebox/dialogs.cpp

[ ... 10.2 ]

/* Insert a menu into the menubar. */
QMenu* menu = new QMenu(tr("&Questions"), this);

QMainWindow::menuBar()->addMenu(menu);

/* Add some choices to the menu. */
menu->addAction(tr("&Ask question"),
                this, SLOT(askQuestion()), tr("Alt+A*"));
menu->addAction(tr("Ask a &dumb question"),
                this, SLOT(askDumbQuestion()), tr("Alt+D*"));
}
```

对 QMenu::addAction(text, target, slot, shortcut) 的每次调用都会创建一个未命名的 QAction 并将其添加到 QMenu 中。然后它会调用其隐藏的基类函数 QWidget::addAction(QAction*)，该函数将新创建的 QAction 添加到 QMenu 的 QAction 列表中，以便在上下文菜单中使用。后者调用将新操作添加到菜单的 QList<QAction*> 中。

### 10.1.1 QActions、QToolbars 和 QActionGroups

因为应用程序可能为用户提供多种不同的方式来发出相同的命令（例如，菜单、工具栏按钮、键盘快捷键），因此将每个命令封装为操作有助于确保整个应用程序中行为一致且同步。QAction 根据需要发出信号并连接到槽。

在 Qt GUI 应用程序中，操作通常通过以下方式之一“触发”：

- 用户单击菜单选项。
- 用户按下快捷键。
- 用户单击工具栏按钮。

QMenu::addAction() 有多个重载形式。我们在示例 10.3 中使用从 QWidget 继承的版本 addAction(QAction*)。

这里可以看到如何将操作添加到菜单、操作组和工具栏中。我们首先从 QMainWindow 派生一个类，并为其配备多个 QAction 成员，以及一个 QActionGroup 和一个 QToolBar。

### 示例 10.3 src/widgets/menus/study.h

```
[ ... ]
class Study : public QMainWindow {
    Q_OBJECT
public:
    explicit Study(QWidget* parent=0);
    public slots:
    void actionEvent(QAction* act);
private:
    QActionGroup* actionGroup;
    QToolBar* toolbar;
1
2
QAction* useTheForce;
QAction* useTheDarkSide;
QAction* studyWithObiWan;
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

- 1. 用于捕获信号
- 2. 用于将操作显示为按钮

此类的构造函数设置菜单并将其安装在已是基类一部分的 QMenuBar 中，如示例 10.4 所示。

### 示例 10.4 src/widgets/menus/study.cpp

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
fightObiWan = addChoice("FightObiWan", "Fight &Obi Wan");
fightMenu -> addAction(fightObiWan);
fightObiWan -> setStatusTip("You'll learn some tricks from him"
" that way for sure!");
[ . . . ]

QMainWindow::menuBar() -> addMenu(useMenu);
QMainWindow::menuBar() -> addMenu(studyMenu);
QMainWindow::menuBar() -> addMenu(fightMenu);

toolbar = new QToolBar("Choice ToolBar", this);
toolbar -> addActions(actionGroup -> actions());

QMainWindow::addToolBar(Qt::LeftToolBarArea, toolbar);

QObject::connect(actionGroup, SIGNAL(triggered(QAction*)),
this, SLOT(actionEvent(QAction*)));

QWidget::move(300, 300);
QWidget::resize(300, 300);
}
```

- 1. 此处使用的一些 `ClassName::` 前缀并非必需，因为函数可以在 `this` 上调用。类名可用于显式调用基类版本，或向读者显示调用的是哪个版本。
- 2. 它已经在一个 `QActionGroup` 中，但我们也将其添加到 `QMenu`。
- 3. 这为每个 `QActions` 在可停靠的小部件中提供了可见按钮。
- 4. 与其为每个操作的信号进行连接，不如对包含它们全部的 `ActionGroup` 执行一次连接。

可以将单个 `QAction triggered()` 信号连接到单个槽。在示例 10.5 中，我们将相关的 `QActions` 分组到 `QActionGroup` 中。如果此组中的任何成员被触发，`QActionGroup` 会发出单个信号 `triggered(QAction*)`，从而可以以统一的方式处理所有这些操作。该信号携带指向被触发的特定操作的指针，以便选择适当的响应。

### 示例 10.5 src/widgets/menus/study.cpp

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

- 1. 将每个操作添加到 QActionGroup，这样我们只需要将一个信号连接到一个槽。

创建后，每个 QAction 通过 addAction() 被添加到三个其他对象中：

- 1. QActionGroup，用于信号处理
- 2. QMenu，QMenuBar 中三个可能的下拉菜单之一
- 3. QToolBar，其中它呈现为按钮

为了使此示例更有趣一些，我们在菜单选项之间建立了一些逻辑依赖关系，以使其与各种电影的情节保持一致。此逻辑在示例 10.6 所示的 actionEvent() 函数中表达。

### 示例 10.6 src/widgets/menus/study.cpp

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
        studyWithYoda->setEnabled(false);
        fightYoda->setEnabled(true);
        studyWithEmperor->setEnabled(true);
        fightEmperor->setEnabled(true);
        fightDarthVader->setEnabled(true);
    }
}

if (act == studyWithObiWan) {
    fightObiWan->setEnabled(true);
    fightDarthVader->setEnabled(true);
    studyWithYoda->setEnabled(true);
}
[...]

if (act == fightObiWan ) {
    if (studyWithEmperor->isChecked() ) {
        msg = "You are victorious!";
    }
    else {
        msg = "You lose.";
        act->setChecked(false);
        studyWithYoda->setEnabled(false);
    }
}
[...]

if (msg == QString()) {
    QMessageBox::information(this, "Result", msg, "ok");
}
}
```

因为所有操作都在 QActionGroup 中，单个 triggered(QAction*) 会导致调用 actionEvent()。

除一个以外的所有菜单选项最初都是禁用的。当用户从可用选项中进行选择时，其他选项会变为启用或禁用，如图 10.3 所示。请注意，按钮与菜单中的选项之间存在一致性。单击启用的按钮会导致相应的菜单项被选中。QAction 存储状态（启用/选中），QMenu 和 QToolBar 提供 QAction 的视图。

