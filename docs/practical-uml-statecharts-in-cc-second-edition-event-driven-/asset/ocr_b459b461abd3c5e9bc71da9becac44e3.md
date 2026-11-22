(10) The data member `thread` is used in some QF ports to hold the thread handle associated with the active object.

(11) The data member `prio` holds the priority of the active object. In QF, each active object has a unique priority. The lowest possible task priority is 1 and higher-priority values correspond to higher-urgency active objects. The maximum allowed active object priority is determined by the macro `QF_MAX_ACTIVE`, which currently cannot exceed 63.

(12) The data member `running` is used in some QF ports to represent whether the active object is `running`. In these ports, writing zero to the running member causes exit from the active object's event loop and cleanly terminates the active object thread.

(13) The function `QActive_start()` starts the active object thread. This function is platform-specific and is explained in Section 7.4.3.

(14) The function `QActive_postFIFO()` is used for direct event posting to the active object's event queue using the FIFO policy.

(15) The function `QActive_postLIFO()` is used for direct event posting to the active object's event queue using the LIFO policy.

(16) The function `QActive_ctor()` is the "constructor" of the `QActive` class. This constructor has the same signature as the constructor of `QHsm` or `QFsm` (see Section 4.5.1 in Chapter 4). In fact, the main job of the `QActive` constructor is to initialize the state machine base class (the member `super`).

**NOTE**

In the C++ version, the `QActive` constructor is protected. This prevents direct instantiation of the `QActive` class, since it is intended only for derivation (the abstract class).

(17) The function `QActive_stop()` stops the execution thread of the active object. This function is platform-specific and is discussed in Chapter 8. Not all QF ports need to define this function.