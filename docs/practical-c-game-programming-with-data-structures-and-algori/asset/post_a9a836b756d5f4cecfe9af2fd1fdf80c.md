
We will also need some UI-specific features other than the usual Entity class:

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

First, we want to be able to show or close any UI popup. We provide two implementations of the Show() function: one that takes a pointer to the UIPopup instance and another that retrieves it by its given name:

```cpp
void UIPopupManager::Show(UIPopup* pp){
history.push(pp);
}
void UIPopupManager::Show(const char* popupName) {
UIPopup* uip = GetPopup(popupName);
if (uip != NULL) Show(uip);
}
```

The Show() function basically just pushes the popup window into the history stack and makes it the top element inside the history stack. We will handle how to draw it in the inherited implementation of UIPopupManager class.

Since our implementation focuses on supporting popup window behavior, the Close() function always closes the most recently opened popup window by removing it from the history stack:

```cpp
void UIPopupManager::Close(){
if (history.size() > 0) history.pop();
}
```

We also have a handy function, IsAnyPopupShown(), which indicates whether a popup is currently being displayed on the screen:

```cpp
bool UIPopupManager::IsAnyPopupShown() {
    return (history.size() > 0);
}
```

The IsAnyPopupShown() function simply checks whether there is a popup instance in the history stack.

Since UIPopupManager and UIPopup only define the basic behaviors of a popup window and its manager, we now need to create actual implementations that generate these popup dialogs and render them on the game screen. This is done in Demo2eUI.cpp and Demo2eUI.h:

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

The preceding code uses GuiWindowBox() to draw a UI window panel and draw a Settings button with GuiButton() in the center of the window panel.

All three popup windows: InGameDialogue, SettingsDialogue, and SoundDialogue are implemented in a similar manner. Now, we can turn our attention to the UI manager class. We created a new class, Demo2eUIManager, which inherits from the base UIPopupManager class to implement our project-specific version of the popup UI manager.

The first thing is that we will have the above three popup windows in Demo2eUIManager:

```cpp
class Demo2eUIManager : public UIPopupManager {
    InGameDialogue Menu;
    SettingsDialogue Settings;
    SoundDialogue Sound;
};
```

So, we can also provide our implementation of GetPopup() function to retrieve popup windows by their names:

```cpp
UIPopup* Demo2eUIManager::GetPopup(const char* name){
    if (!strcmp(name, "Menu")) return &Menu;
    else if (!strcmp(name, "Settings")) return &Settings;
    else if (!strcmp(name, "Volume")) return &Sound;
    return NULL;
}
```

Using a name to locate the object we want is a simple but not ideal approach; however, it will suffice for now.

Next, we need to render the topmost (currently active) popup window. This is where UI elements differ from the entities we've worked with before. In most video games, UI elements exist outside the game world and are always rendered on top of the game screen, after everything in the game world has been rendered:

```cpp
void Demo2e::DrawGUI(){ Manager.Draw(); }
```

In the Demo2e project's Update() function, we will check whether the player has pressed the M key to open the first top-level menu, InGameDialogue. Once this menu is shown, its Update() method will be called every frame. If you press the S key, it will then open the SettingsDialogue child popup, and now, its Update() function is called every frame. If you press V, it will open the SoundDialogue child popup. In each dialog, if you hit the backspace key, it will return to the previous popup.

## Common operations on the stack

Let's explore the following operations on the stack: accessing data and searching the entire stack, among others.

### Accessing a specific element

Unlike an array or list, a stack has only one end access – pop data out from the top of the stack, and push data onto the top of the stack. This is a fast O(1) operation.

### Enumerating elements in the stack

The elements in a stack can be retrieved by continuously popping the topmost element until the stack is empty. It's an O(n) operation, with respect to the depth of the stack.

## Queue

A queue is a linear data structure that follows the FIFO principle. In a queue, data is entered from one end and retrieved from the other. An example of a queue is a line of consumers waiting for a resource, where the consumer who arrives first is served first. Figure 2.16 demonstrates how a typical queue works:

![](img/175d555d71dc6eb73bedfa229b3f8dfe_83_0.png)

Figure 2.16 - Inserting and popping actions

In video games, player inputs (such as keystrokes or mouse clicks) and system events (such as collision detection or AI decisions) might be processed asynchronously. A queue can be used to store these events as they occur and process them in order during the game's update loop. This ensures all important events get processed according to the order they received.

The standard C++ library has a std::queue implementation.

### The sample project

Demo2f uses a queue to implement an action-event system with the entities to simulate a one-on-one real-time battle system. This project is also the concluding sample project for this chapter. It uses more than one kind of data structure to implement a real playable real-time action game: a player character deathmatch with an enemy character. Figure 2.17 shows how Demo2f looks like:

![](img/175d555d71dc6eb73bedfa229b3f8dfe_84_0.png)

Figure 2.17 – Demonstrating a 1v1 battle session

The gameplay rules are simple: both the player and the enemy can attack each other in real time. However, there's a catch—after issuing an attack, there is a cooldown period (randomly between 1 to 3 seconds) before the next attack can be issued. Both the player and the enemy must wait for the cooldown to finish before launching another attack. Each attack deals 10 to 20 points of damage, so with an initial 100 HP, either side can be defeated in as few as five rounds of attacks.

### Action event system implementation

Since attacks can occur at any time after cooling down, we will implement an event queue for both the player and enemy entities. Each entity will have an associated event queue to store action events, which will be processed during the entity's usual update() function.

The event is defined as an ActionEvent class:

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

Each event contains a unique Id and a data value. You can extend the data carried by the event to accommodate future needs.

Since both the player and enemy require an event queue but TerraEntity does not, we will create a new class, AliveEntity, from which both PlayerEntity and EnemyEntity will inherit:

```cpp
class AliveEntity : public Entity {
int HP;
queue<ActionEvent*> eventsQueue;
AliveEntity* _target;
void AddAction(ActionId id, int value);
};
```

In the preceding code, we move HP from the Entity class in the previous example to this one and define a new queue, eventsQueue, to hold a sequence of ActionEvent objects added to this entity. A new function, AddAction, is for the caller to add a new ActionEvent into this entity's eventsQueue. The queue is processed in the Update() function of this entity:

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

Next, let's move on to the aspects of handling damage and defeat.
