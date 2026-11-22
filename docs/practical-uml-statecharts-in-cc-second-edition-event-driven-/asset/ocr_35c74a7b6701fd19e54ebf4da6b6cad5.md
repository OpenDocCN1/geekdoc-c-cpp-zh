Section 8.2). If you use the QK preemptive kernel, you need to include the qk_port.h header file (see Chapter 10).

+   (19) You include the qep_port.h header file (see Section 8.1.4) if you derive QActive from QHsm or QSsm. Since the QHsm base class is the default, most of the time you need to include qep_port.h.

If you choose to replace QEP with your own event processor, you need to include the qevent.h header file instead of qep_port.h. In addition, you might need to include the <stdint.h> header file and define the macros described in Listing 8.2.

+   (20) You need to include the qqueue.h header file if you use the native QF event queue for active objects. You might also want to include qevque.h if your applications use the "raw" thread-safe queues (see Section 7.8.4 in Chapter 7) or event deferral via QActive_defer() / QActive_recall() mechanism (see Section 7.5.4 in Chapter 7).

+   (21) You need to include the qmpool.h header file if you use the native QF memory pool for event pools. You might also want to include qmpool.h if your applications use the native QF memory pools for allocating memory (see Section 7.9 in Chapter 7).

+   (22) You need to include the qvanilla.h header file only if you are using the native QF "vanilla" kernel. Note that qvanilla.h already includes qqueue.h, qmpool.h, and qpset.h, so you don't need to repeat them again.

+   (23) You always need to include the platform-independent QF header file qf.h. Typically, you include qf.h as the last header file because it generally depends on the other header files. For example, the type definitions of the operating system-dependent data members of QActive must be defined before the QActive class declaration located in qf.h.

# Interface Used Only Inside QF, But Not in Applications

Below this line, you specify the elements of the PAL that are used only inside QF to adapt the framework source code to the particular platform. These elements are generally not used in the applications. I apply the naming convention of terminating