object's event queue using the LIFO policy, which guarantees that the recalled event will be the very next to process. (If other events were allowed to overtake the recalled event, the state machine might transition to a state where the recalled event would no longer be convenient.) The state machine will then handle the event like any other request coming at the convenient time. This is the central point of the Deferred Event design pattern.

+   (11,12) The recalled event is inspected only to notify the user but not to handle it.

+   (13) Before the "busy" superstate defers the request, it checks to see whether the private event queue can accept a new deferred event.

+   (14) If so, the event is deferred by calling the QActive_defer() QF function.

+   (15) Otherwise, the request is ignored and the user is notified about this fact.

NOTE
Losing events like this is often unacceptable. In fact, the default policy of QF is to fail an internal assertion whenever an event could be lost. In particular, the QActive_defer() function would fire an internal assertion if the event queue could not accept the deferred event. You can try this option by commenting out the if statement in Listing 5.3(13).

Figure 5.8 shows a variation of the Deferred Event state pattern, in which the state machine has the "canonical" structure recommended by the Ultimate Hook pattern. The "busy" state becomes the superstate of all states, including "idle." The "idle" substage overrides the NEW_REQUEST event. All other substates of "busy" rely on the default event handling inside the "busy" superstate, which defers the NEW_REQUEST event. You

![](bbox=[0.156, 0.7, 0.892, 0.892])

Figure 5.8: A variation of the Deferred Event state pattern.