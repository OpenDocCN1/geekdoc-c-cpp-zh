

ACTION_POINTER_UP) 和触发它的指针 ID，分别。调用 getPointerCount 来查找这是否是多点触控事件，如清单 15-25 所示。

**清单 15-25：处理多点触控事件**

```java
@Override
public boolean onTouchEvent(MotionEvent event) {
    int action = event.getAction();
    if (event.getPointerCount() > 1) {
        int actionPointerId = action & MotionEvent.ACTION_POINTER_ID_MASK;
        int actionIndex = action >> MotionEvent.ACTION_MASK;
        // Do something with the pointer ID and event.
    }
    return super.onTouchEvent(event);
}
```

MotionEvent 还包含当前屏幕接触点的坐标。您可以使用 getX 和 getY 方法访问这些坐标。这些方法返回相对于响应 View 或 Activity 的坐标。

在多点触控事件的情况下，每个 MotionEvent 都包含每个指针的当前位置。要查找给定指针的位置，请将其索引传递给 getX 或 getY 方法。请注意，其索引不等于指针 ID。要查找给定指针的索引，请使用 findPointerIndex 方法，传入您需要其索引的指针 ID，如清单 15-26 所示。

**清单 15-26：查找屏幕触摸坐标**

```java
int xPos = -1;
int yPos = -1;
if (event.getPointerCount() > 1) {
    int actionPointerId = action & MotionEvent.ACTION_POINTER_ID_MASK;
    int actionIndex = action >> MotionEvent.ACTION_MASK;
    int pointerIndex = findPointerIndex(actionPointerId);
    xPos = (int)event.getX(pointerIndex);
    yPos = (int)event.getY(pointerIndex);
} else {
    // Single touch event.
    xPos = (int)event.getX();
    yPos = (int)event.getY();
}
```

MotionEvent 参数还包括使用 getPressure 方法应用于屏幕的压力，该方法返回通常介于 0（无压力）和 1（正常压力）之间的值。

> 取决于硬件的校准，可能会返回大于 1 的值。

最后，您还可以使用 getSize 方法确定当前接触区域的标准化大小。该方法返回 0 到 1 之间的值，其中 0 表示非常精确的测量，1 表示可能发生“胖指触摸”事件，即用户可能并未有意按下任何内容。

## 跟踪移动

每当当前触摸接触位置、压力或大小发生变化时，就会使用 ACTION_MOVE 操作触发一个新的 onTouchEvent。

除了前面描述的字段外，MotionEvent 参数还可以包含历史值。此历史记录表示先前处理的 onTouchEvent 和当前 onTouchEvent 之间发生的所有移动事件，使 Android 能够缓冲快速的移动变化，以提供移动数据的精细捕获。

您可以通过调用 getHistorySize 来查找历史记录的大小，它返回当前事件可用的移动位置数量。然后，您可以使用一系列 getHistorical* 方法并传入位置索引，来获取每个历史事件的时间、压力、大小和位置，如清单 15-27 所示。请注意，与前面描述的 getX 和 getY 方法一样，您可以传入指针索引值来跟踪多个光标的历史触摸事件。

**清单 15-27：查找历史触摸事件值**

```java
int historySize = event.getHistorySize();
long time = event.getHistoricalEventTime(i);

if (event.getPointerCount() > 1) {
    int actionPointerIndex = action & MotionEvent.ACTION_POINTER_INDEX_MASK;
    int pointerIndex = findPointerIndex(actionPointerId);
    for (int i = 0; i < historySize; i++) {
        float pressure = event.getHistoricalPressure(pointerIndex, i);
        float x = event.getHistoricalX(pointerIndex, i);
        float y = event.getHistoricalY(pointerIndex, i);
        float size = event.getHistoricalSize(pointerIndex, i);
        // TODO: Do something with each point
    }
} else {
    for (int i = 0; i < historySize; i++) {
        float pressure = event.getHistoricalPressure(i);
        float x = event.getHistoricalX(i);
        float y = event.getHistoricalY(i);
        float size = event.getHistoricalSize(i);
        // TODO: Do something with each point
    }
}
```

处理移动事件的常规模式是先处理每个历史事件，然后处理当前 MotionEvent 值，如清单 15-28 所示。

**清单 15-28：处理触摸屏移动事件**

```java
@Override
public boolean onTouchEvent(MotionEvent event) {
    int action = event.getAction();
    switch (action) {
    case (MotionEvent.ACTION_MOVE) {
        int historySize = event.getHistorySize();
        for (int i = 0; i < historySize; i++) {
            float x = event.getHistoricalX(i);
            float y = event.getHistoricalY(i);
            processMovement(x, y);
        }

        float x = event.getX();
        float y = event.getY();
        processMovement(x, y);

        return true;
    }
    }

    return super.onTouchEvent(event);
}

private void processMovement(float _x, float _y) {
    // Todo: Do something on movement.
}
```

## 使用 On Touch 监听器

您可以通过将 OnTouchListener 附加到任何 View 对象并使用 setOnTouchListener 方法来监听触摸事件，而无需对现有 View 进行子类化。清单 15-29 演示了如何在 Activity 中为现有 View 分配新的 OnTouchListener 实现。

**清单 15-29：将 On Touch 监听器分配给现有 View**

```java
myView.setOnTouchListener(new OnTouchListener() {
    public boolean onTouch(View _view, MotionEvent _event) {
        // TODO Respond to motion events
        return false;
    }
});
```

## 使用设备按键、按钮和 D-Pad

所有硬件按键的按钮和按键事件均由活动 Activity 或聚焦 View 的 onKeyDown 和 onKeyUp 处理程序处理。这包括键盘按键、D-Pad、音量、返回、拨号和挂断按钮。唯一的例外是 _主页_ 键，它被保留以确保用户永远不会被锁定在应用程序内。

要使您的 View 或 Activity 对按钮按下做出反应，请重写 onKeyUp 和 onKeyDown 事件处理程序，如清单 15-30 所示。

**清单 15-30：处理按键事件**

```java
@Override
public boolean onKeyDown(int _keyCode, KeyEvent _event) {
    // Perform on key pressed handling, return true if handled
    return false;
}

@Override
public boolean onKeyUp(int _keyCode, KeyEvent _event) {
    // Perform on key released handling, return true if handled
    return false;
}
```

keyCode 参数包含正在按下的键的值；将其与 KeyEvent 类中可用的静态键码值进行比较，以执行特定于键的处理。

KeyEvent 参数还包括 isAltPressed、isShiftPressed 和 isSymPressed 方法，用于确定功能键、Shift 键和符号/Alt 键是否也被按住。静态 isModifierKey 方法接受 keyCode 并确定此按键事件是否由用户按下这些修饰键之一触发。

## 使用 On Key 监听器

要响应 Activity 中现有 View 内的按键按下，请实现 OnKeyListener，并使用 setOnKeyListener 方法将其分配给 View。OnKeyListener 不为按键按下和按键释放事件实现单独的方法，而是使用单个 onKey 事件，如清单 15-31 所示。

**清单 15-31：在 Activity 中实现 On Key 监听器**

```java
myView.setOnKeyListener(new OnKeyListener() {
    public boolean onKey(View v, int keyCode, KeyEvent event) {
        // TODO Process key press event, return true if handled
        return false;
    }
});
```

使用 keyCode 参数查找按下的键。KeyEvent 参数用于确定键是被按下还是释放，其中 ACTION_DOWN 表示按键按下，ACTION_UP 表示释放。

