(10) I use the typedef to define the shorter name Ship equivalent to struct ShipTag.

(11-14) These four functions are called state-handler functions because they correspond one to one to the states of the Ship state machine shown in Figure 1.6. For example, the Ship_active() function represents the “active” state. The QEP event processor calls the state-handler functions to realize the UML semantics of state machine execution. All state-handler functions have the same signature. A state-handler function takes the state machine pointer and the event pointer as arguments and returns the status of the operation back to the event processor—for example whether the event was handled or not. The return type QState of state-handler functions is typedef’ed to uint8_t as QState in the header file <qp>/qp\include\qep.h.

> NOTE
> 
> I use a simple naming convention to strengthen the association between the structures and the functions designed to operate on these structures. First, I name the functions by combining the typedef’ed structure name with the name of the operation (e.g., Ship_active). Second, I always place the pointer to the structure as the first argument of the associated function, and I always name this argument “me” (e.g., Ship_active(Ship *me, ...)).

(15) In addition to state-handler functions, every state machine must declare the initial pseudostate, which QEP invokes to execute the topmost initial transition (see Figure 1.6(1)). The initial pseudostate handler has a signature identical to the regular state-handler function.

(16) In this line I statically allocate the storage for the Ship active object. Note that the object ship_ is defined as static so that it is accessible only locally at the file scope of the ship.c file.

(17) In this line I define and initialize the global pointer AO_Ship to the Ship active object (see also Listing 1.2(10)). This pointer is “opaque” because it treats the Ship object as the generic QActive base structure rather than the specific Ship structure. The power of an “opaque” pointer is that it allows me to completely hide the definition of the Ship structure and make it inaccessible to the rest of the application. Still, the other application components can access the Ship object to post events directly to it via the QActive_postFIFO(QActive *me, QEvent const *e) function.