

## 图 A-7 gevents.h 接口 (第 3 页，共 14 页)

```
/*
 * Type: KeyCodes
 * This enumeration type defines the constants for the special keys on the
 * keyboard. These values begin after the char range.
 */
enum KeyCodes {
    ESCAPE_KEY = 256,
    DELETE_KEY,
    TAB_KEY,
    RETURN_KEY,
    CLEAR_KEY,
    ENTER_KEY,
    UP_ARROW_KEY,
    DOWN_ARROW_KEY,
    LEFT_ARROW_KEY,
    RIGHT_ARROW_KEY,
    HELP_KEY,
    HOME_KEY,
    PAGE_UP_KEY,
    PAGE_DOWN_KEY,
    FORWARD_DEL_KEY,
    END_KEY,
    F1_KEY,
    F2_KEY,
    F3_KEY,
    F4_KEY,
    F5_KEY,
    F6_KEY,
    F7_KEY,
    F8_KEY,
    F9_KEY,
    F10_KEY,
    F11_KEY,
    F12_KEY,
    F13_KEY,
    F14_KEY,
    F15_KEY,
};

/* Forward definitions */
class GWindowEvent;
class GActionEvent;
class GTimerEvent;
class GMouseEvent;
class GKeyEvent;
```

## 图 A-7 gevents.h 接口 (第 4 页，共 14 页)

```
/*
 * Class: GEvent
 * ------------
 * This class is the root of the hierarchy for all events.  The primary
 * purpose of this general class is as the parameter to the waitForEvent
 * and getNextEvent functions.  Code that uses these functions to wait for
 * events of more than one class must typically cast the event to the
 * appropriate subclass, as illustrated in the sample code that accompanies
 * the prototypes for those functions.
 */

class GEvent {

public:

/*
 * Constructor: GEvent
 * Usage: GEvent event;
 * -------------------
 * Ensures that an event is properly initialized to a NULL event.
 */

GEvent();

/*
 * Method: getEventClass
 * Usage: EventClassType eventClass = e.getEventClass();
 * ------------------------------------------------------
 * Returns the enumerated type constant indicating the class of the event.
 */

EventClassType getEventClass() const;

/*
 * Method: getEventTime
 * Usage: double time = e.getEventTime();
 * -------------------------------------
 * Returns the system time in milliseconds at which the event occurred.  To
 * ensure portability among systems that represent time in different ways,
 * the Stanford CPPlib packages use type double to represent time, which is
 * always encoded as the number of milliseconds that have elapsed since
 * 00:00:00 UTC on January 1, 1970, which is the conventional zero point
 * for computer-based time systems.
 */

double getEventTime() const;
```

## 图 A-7 gevents.h 接口 (第 5 页，共 14 页)

```
/* Method: getModifiers
 * Usage: int modifiers = e.getModifiers();
 * ----------------------------------------------------------
 * Returns an integer whose bits indicate what modifiers are in effect.  To
 * check whether the shift key is down, for example, one could use the
 * following code:
 *
 *     if (e.getModifiers() & SHIFT_DOWN) . . .
 */

int getModifiers() const;

/* Method: toString
 * Usage: string str = e.toString();
 * ----------------------------------------------------------
 * Converts the event to a human-readable representation of the event.
 */

virtual std::string toString() const;

/* Operator: bool
 * Usage: if (e) . . .
 * ----------------------------------------------------------
 * Converts the event to a Boolean value which is true if the event is
 * valid.
 */

operator bool() const;

#include "private/geventpriv.h"
};
```

## 图 A-7 gevents.h 接口 (第 6 页，共 14 页)

```
/*
 * Function: startIntervalTimer
 * Usage: startIntervalTimer(delay);
 *        startIntervalTimer(delay, count);
 * ----------------------------------
 * Starts an interval timer that fires a timer event repeatedly every delay
 * milliseconds.  The count parameter, if specified, indicates the maximum
 * number of events to fire; if this parameter is missing, the timer
 * continues to fire until it is stopped.
 */

void startIntervalTimer(double delay);
void startIntervalTimer(double delay, int count);

/*
 * Function: stopIntervalTimer
 * Usage: stopIntervalTimer();
 * ----------------------------------
 * Stops the interval timer.
 */

void stopIntervalTimer();

/*
 * Function: postEvent
 * Usage: postEvent(e);
 * ----------------------------------
 * Adds the event to the end of the event queue.
 */

void postEvent(GEvent e);
```

## 图 A-7 gevents.h 接口 (第 7 页，共 14 页)

```
/*
 * Function: waitForEvent
 * Usage: waitForEvent(e);
 *
 * Dismisses the process until an event occurs.  When it does, the
 * waitForEvent function returns with the details of the event.  The
 * parameter e can be either a general GEvent variable or one of the
 * specific subclasses.  In the former case, the function returns when any
 * event occurs.  Clients should use this approach if they need to respond
 * to more than one class of event.  As an example, the following code is
 * the canonical event loop for an animated application that needs to
 * respond to mouse, key, and timer events:
 *
 * startIntervalTimer(ANIMATION_DELAY_IN_MILLISECONDS);
 * while (true) {
 *    GEvent e;
 *    waitForEvent(e);
 *    switch (e.getEventClass()) {
 *    case TIMER_EVENT:
 *       handleAnimationStep();
 *    case MOUSE_EVENT:
 *       handleMouseEvent(GMouseEvent(e));
 *       break;
 *    case KEY_EVENT:
 *       handleKeyEvent(GKeyEvent(e));
 *       break;
 *    }
 * }
 *
 * For applications that are interested only in mouse events, for example,
 * this code can be simplified as follows:
 *
 * while (true) {
 *    GMouseEvent e;
 *    waitForEvent(e);
 *    handleMouseEvent(e);
 * }
 */
void waitForEvent(GEvent & e);
void waitForEvent(GWindowEvent & e);
void waitForEvent(GActionEvent & e);
void waitForEvent(GTimerEvent & e);
void waitForEvent(GMouseEvent & e);
void waitForEvent(GKeyEvent & e);
```

## 图 A-7 gevents.h 接口 (第 8 页，共 14 页)

```
/* Function: waitForClick
 * Usage: waitForClick();
 *        waitForClick(mouseEvent);
 * ------------------------------
 * Waits for a mouse click to occur anywhere in the window, discarding any
 * other events. If the client passes a GMouseEvent as a reference
 * parameter, the function will fill in the details of the click event.
 */

void waitForClick();
void waitForClick(GMouseEvent & mouseEvent);

/* Function: getNextEvent
 * Usage: if (getNextEvent(e)) . . .
 * ------------------------------
 * Checks to see if there are any events waiting on the event queue. If
 * so, getNextEvent fills in the structure of the event with the first
 * event in the queue and returns true. If there are no events,
 * getNextEvent returns false. As with waitForClick, the parameter e can
 * be either a GEvent variable or one of the specific subclasses. Clients
 * should use this form of the call if they need to support animation in
 * the main thread, as in the following code example:
 *
 * while (true) {
 *    GEvent e;
 *    if (getNextEvent(e)) {
 *       switch (e.getEventClass()) {
 *          case MOUSE_EVENT:
 *             handleMouseEvent(GMouseEvent(e));
 *             break;
 *          case KEY_EVENT:
 *             handleKeyEvent(GKeyEvent(e));
 *             break;
 *          . . .
 *       }
 *    } else
 *       takeAnimationStep();
 * }
 */

bool getNextEvent(GEvent & e);
bool getNextEvent(GWindowEvent & e);
bool getNextEvent(GActionEvent & e);
bool getNextEvent(GTimerEvent & e);
bool getNextEvent(GMouseEvent & e);
bool getNextEvent(GKeyEvent & e);
```

## 图 A-7 gevents.h 接口 (第 9 页，共 14 页)

```
/*
 * Class: GWindowEvent
 *
 * This event subclass represents a window event.
 */

class GWindowEvent : public GEvent {

public:

/* Constructor: GWindowEvent
 * Usage: GWindowEvent windowEvent;
 *        GWindowEvent windowEvent(e);
 *        GWindowEvent windowEvent(type, gw);
 *
 * Creates a GWindowEvent using the specified parameters or those taken
 * from the more general event e.
 */
GWindowEvent();
GWindowEvent(GEvent e);
GWindowEvent(GWindowEventType type, GWindow gw);

/* Method: getEventType
 * Usage: WindowEventType type = e.getEventType();
 *
 * Returns the enumerated type constant corresponding to the specific type
 * of window event.
 */
WindowEventType getEventType() const;

/* Method: getWindow
 * Usage: GWindow gw = e.getWindow();
 *
 * Returns the graphics window in which this event occurred.
 */
GWindow getWindow() const;

/* Method: toString
 * Usage: string str = e.toString();
 *
 * Converts the event to a human-readable representation of the event.
 */
std::string toString() const;

};
```

