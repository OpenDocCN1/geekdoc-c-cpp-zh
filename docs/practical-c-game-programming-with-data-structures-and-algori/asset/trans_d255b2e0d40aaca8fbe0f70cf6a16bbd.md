

我们还需要一些 UI 特定的功能，而不仅仅是通常的 Entity 类：

```cpp
class UIPopupManager {
public: //...
void Show(UIPopup *);
void Show(const char *popupName);
void Close();
bool IsAnyPopupShown();
virtual UIPopup* GetPopup(const char *name) = 0;
};
```

首先，我们希望能够显示或关闭任何 UI 弹出窗口。我们为 Show() 函数提供了两种实现：一种接受 UIPopup 实例的指针，另一种通过给定名称检索它：

```cpp
void UIPopupManager::Show(UIPopup* pp){
history.push(pp);
}
void UIPopupManager::Show(const char* popupName) {
UIPopup* uip = GetPopup(popupName);
if (uip != NULL) Show(uip);
}
```

Show() 函数基本上只是将弹出窗口推入历史记录栈，并使其成为历史记录栈中的顶部元素。我们将在 UIPopupManager 类的继承实现中处理如何绘制它。

由于我们的实现专注于支持弹出窗口行为，Close() 函数始终通过从历史记录栈中移除它来关闭最近打开的弹出窗口：

```cpp
void UIPopupManager::Close(){
if (history.size() > 0) history.pop();
}
```

我们还有一个方便的函数，IsAnyPopupShown()，它指示当前屏幕上是否正在显示弹出窗口：

```cpp
bool UIPopupManager::IsAnyPopupShown() {
    return (history.size() > 0);
}
```

IsAnyPopupShown() 函数只是检查历史记录栈中是否存在弹出窗口实例。

由于 UIPopupManager 和 UIPopup 仅定义了弹出窗口及其管理器的基本行为，我们现在需要创建实际实现来生成这些弹出对话框并在游戏屏幕上呈现它们。这在 Demo2eUI.cpp 和 Demo2eUI.h 中完成：

```cpp
void InGameDialogue::Draw() {
    Rectangle r;
    if ((GuiWindowBox(CenterRectangle(r, 800, 600), "In Game Menu") == 1){
        mgr->Close();
        return;
    }

    if (GuiButton(CenterRectangle(r, 300, 60), "Settings"))
        mgr->Show(mgr->GetPopup("Settings"));
}
```

前面的代码使用 GuiWindowBox() 绘制 UI 窗口面板，并使用 GuiButton() 在窗口面板中心绘制一个 Settings 按钮。

所有三个弹出窗口：InGameDialogue、SettingsDialogue 和 SoundDialogue 都以类似的方式实现。现在，我们可以将注意力转向 UI 管理器类。我们创建了一个新类，Demo2eUIManager，它从基类 UIPopupManager 继承，以实现我们项目特定版本的弹出 UI 管理器。

首先，我们将在 Demo2eUIManager 中拥有上述三个弹出窗口：

```cpp
class Demo2eUIManager : public UIPopupManager {
    InGameDialogue Menu;
    SettingsDialogue Settings;
    SoundDialogue Sound;
};
```

因此，我们也可以提供 GetPopup() 函数的实现，以按名称检索弹出窗口：

```cpp
UIPopup* Demo2eUIManager::GetPopup(const char* name){
    if (!strcmp(name, "Menu")) return &Menu;
    else if (!strcmp(name, "Settings")) return &Settings;
    else if (!strcmp(name, "Volume")) return &Sound;
    return NULL;
}
```

使用名称来定位我们想要的对象是一种简单但不理想的方法；不过，目前这已经足够了。

接下来，我们需要呈现最顶层（当前活动）的弹出窗口。这就是 UI 元素与我们之前使用过的实体不同的地方。在大多数视频游戏中，UI 元素存在于游戏世界之外，并且始终在游戏世界中的所有内容呈现后，绘制在游戏屏幕最上方：

```cpp
void Demo2e::DrawGUI(){ Manager.Draw(); }
```

在 Demo2e 项目的 Update() 函数中，我们将检查玩家是否按下了 M 键以打开第一个顶级菜单 InGameDialogue。一旦显示此菜单，其 Update() 方法将每帧调用一次。如果按下 S 键，它将打开 SettingsDialogue 子弹出窗口，此时其 Update() 函数将每帧调用一次。如果按下 V，它将打开 SoundDialogue 子弹出窗口。在每个对话框中，如果按下退格键，它将返回到上一个弹出窗口。

## 常见的栈操作

让我们探索栈上的以下操作：访问数据和搜索整个栈等。

### 访问特定元素

与数组或列表不同，栈只有一端访问——从栈顶弹出数据，并将数据推入栈顶。这是一个快速的 O(1) 操作。

### 枚举栈中的元素

栈中的元素可以通过不断弹出最顶层元素直到栈为空来检索。这是一个 O(n) 操作，与栈的深度有关。

## 队列

队列是一种遵循 FIFO 原则的线性数据结构。在队列中，数据从一端进入，从另一端取出。队列的一个例子是等待资源的消费者队列，先到达的消费者先得到服务。图 2.16 演示了典型队列的工作原理：

![](img/175d555d71dc6eb73bedfa229b3f8dfe_83_0.png)

图 2.16 - 插入和弹出操作

在视频游戏中，玩家输入（如按键或鼠标点击）和系统事件（如碰撞检测或 AI 决策）可能会异步处理。可以使用队列在事件发生时存储它们，并在游戏更新循环中按顺序处理。这确保所有重要事件都按照接收顺序进行处理。

标准 C++ 库有 std::queue 实现。

### 示例项目

Demo2f 使用队列来实现与实体的动作-事件系统，以模拟一对一实时战斗系统。这个项目也是本章的示例项目。它使用多种数据结构来实现一个真正可玩的实时动作游戏：玩家角色与敌人角色的死亡竞赛。图 2.17 展示了 Demo2f 的外观：

![](img/175d555d71dc6eb73bedfa229b3f8dfe_84_0.png)

图 2.17 – 演示一对一战斗会话

游戏规则很简单：玩家和敌人都可以实时互相攻击。然而有个问题——在发出攻击后，在下一次攻击发出前有一个冷却时间（随机在 1 到 3 秒之间）。玩家和敌人都必须等待冷却结束才能发起另一次攻击。每次攻击造成 10 到 20 点伤害，因此在初始 100 HP 下，任何一方都可能在最少五轮攻击中被击败。

### 动作事件系统实现

由于攻击可以在冷却后的任何时间发生，我们将为玩家和敌人实体实现一个事件队列。每个实体都将有一个关联的事件队列来存储动作事件，这些事件将在实体的常规 update() 函数中处理。

事件定义为 ActionEvent 类：

```cpp
typedef enum {
    ApplyDamage = 1,
    LostLife
} ActionId;

struct ActionEvent{
    ActionId id;
    int Value;
};
```

每个事件包含一个唯一的 Id 和一个数据值。你可以扩展事件携带的数据以满足未来需求。

由于玩家和敌人都需要事件队列，但 TerraEntity 没有，我们将创建一个新类 AliveEntity，PlayerEntity 和 EnemyEntity 都将从中继承：

```cpp
class AliveEntity : public Entity {
int HP;
queue<ActionEvent*> eventsQueue;
AliveEntity* _target;
void AddAction(ActionId id, int value);
};
```

在前面的代码中，我们将 HP 从前一个示例的 Entity 类移到这个类，并定义一个新队列 eventsQueue，用于保存添加到此实体的一系列 ActionEvent 对象。一个新函数 AddAction，用于调用者将新的 ActionEvent 添加到此实体的 eventsQueue 中。该队列在此实体的 Update() 函数中处理：

```cpp
void AliveEntity::Update(float elapsedTime) {
while (!eventsQueue.empty()) {
ActionEvent* currentEvent = eventsQueue.front();
eventsQueue.pop();
switch (currentEvent->Id) {
case ApplyDamage:
DealDamage(currentEvent->Value); break;
case LostLife:
Die(); break;
}
}
__super::Update(elapsedTime);
}
```

接下来，让我们继续处理伤害和失败的方面。

