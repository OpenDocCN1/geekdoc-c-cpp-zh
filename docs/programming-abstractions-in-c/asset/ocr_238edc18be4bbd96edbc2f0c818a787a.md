# FIGURE A-7 The gevents.h Interface (page 8 of 14)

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