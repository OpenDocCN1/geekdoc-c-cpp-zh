![](bbox=[0.18, 0.1, 0.82, 0.42])

Figure 12.2: Building a QP-nano application.

# 12.3 QP-nano Structure

Figure 12.3 shows the main QP-nano elements and their relation to the application-level code, such as the “Fly ’n’ Shoot” game example. As all real-time frameworks, QP-nano provides the central base class QActive for derivation of concrete active objects. The QActive class is abstract, which means that it is not intended for direct instantiation but rather only for derivation of active object structures, such as Ship, Missile, and Tunnel shown in Figure 12.3 (see also the sidebar “Single Inheritance in C++” in Chapter 1).

By default, the QActive class derives from the QHsm hierarchical state machine class defined in the QEP-nano event processor. This means that by virtue of inheritance, active objects are HSMs and inherit the init() and dispatch() state machine interface. QActive also contains the active object priority, which identifies the active object thread of execution, as well as an event queue and a time event counter.

As an option, you can configure QP-nano to derive QActive from the simpler, nonhierarchical state machine class QFsm. By doing this, you eliminate the hierarchical state machine code, which can save you some 300-500 bytes of ROM, depending on the code density of your target CPU.

2 Concrete class is the OOP term and denotes a class that has no abstract operations or protected constructors. Concrete class can be instantiated, as opposed to abstract class, which cannot be instantiated.