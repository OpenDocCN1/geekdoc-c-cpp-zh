+   (4) The macro QF_ACTIVE_INIT_() specifies the name of the base class init() function.

+   (5) The macro QF_ACTIVE_DISPATCH_() specifies the name of the base class dispatch() function.

+   (6) The macro QF_ACTIVE_STATE_ specifies the type of the parameter for the base class constructor.

By defining the macros QF_ACTIVE_XXX_ to your own class, you can eliminate the dependencies between the QF framework and the QEP event processor. In other words, you can replace QEP with your own event processor, perhaps based on one of the techniques discussed in Chapter 3, or not based on state machines at all (e.g., you might want to try protothreads [Dunkels+ 06]). Consider the following definitions:

```
#define QF_ACTIVE_SUPER_        MyClass
#define QF_ACTIVE_CTOR_(me_, ini_)  MyClass_ctor((me_), (ini_))
#define QF_ACTIVE_INIT_(me_, e_)    MyClass_init((me_), (e_))
#define QF_ACTIVE_DISPATCH_(me_, e_) MyClass_dispatch((me_), (e_))
#define QF_ACTIVE_STATE_        void*
```

+   (7) The first member super specifies the base class for QActive (see the sidebar “Single Inheritance in C++” in Chapter 1).

+   (8) The type of the event queue member equeue is platform-specific. For example, in the standalone QF configurations, the macro QF_EQUEUE_TYPE is defined as the native QF event queue QEqueue (see Section 7.8). However, when QF is based on an external RTOS, the event queue might be implemented with a message queue of the underlying RTOS.

+   (9) The data member osObject is used in some QF ports to block the native QF event queue. The osObject data member is necessary when the underlying OS does not provide an adequate queue facility, so the native QF queue must be used. In that case the osObject data member holds an OS-specific primitive to efficiently block the native QF event queue when the queue is empty. See Chapter 8, “POSIX QF Port,” for an example of using the osObject data member.