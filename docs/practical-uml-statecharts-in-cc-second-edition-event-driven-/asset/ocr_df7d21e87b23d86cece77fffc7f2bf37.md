(1) The ucos_ii.h header file contains the platform-independent µC/OS-II API as well as platform-specific declarations, such as µC/OS-II portable integer data types defined in the os_cpu.h header file.

(2) I decided to define the C99-standard exact-width integers in terms of µC/OS-II portable integer data types. The idea is to consistently reuse the same data types that you need to define for µC/OS-II anyway.

(3) As always, the platform-specific qep_port.h header file must include the platform-independent QEP interface.

# 8.3.2 The qf_port.h Header File

The integration between QF and µC/OS-II occurs at a higher level than in the “vanilla” port. The QF port to µC/OS-II uses less of the native QF facilities and more µC/OS-II services. Listing 8.15 shows the qf_port.h header file for µC/OS-II. The only piece of this file that you need to potentially adapt from one µC/OS-II port to another is the QF critical section definition.

Listing 8.15 The qf_port.h header file for µC/OS-II. The µC/OS-II API calls are shown in boldface

#ifndef qf_port_h
#define qf_port_h

(1) #define QF_EQUEUE_TYPE OS_EVENT *
(2) #define QF_THRD_TYPE INT8U

/* The maximum number of active objects in the application */
(3) #define QF_MAX_ACTIVE OS_MAX_TASKS

/* µC/OS-II critical section operations (critical section method 3) */
(4) #define QF_INT_KEY_TYPE OS_CPU_SR
(5) #define QF_INT_LOCK_KEY(key) (key = OS_CPU_SaveSR())
(6) #define QF_INT_UNLOCK_KEY(key) OSCPURestoreSR(key)

(7) #include "qep_port.h" /* QEP port, includes the master uC/OS-II include */
(8) #include "queues.h" /* native QF event queue for deferring events */
(9) #include "qf.h" /* QF platform-independent public interface */

/**********************************************************************
 * interface used only inside QF, but not in applications
 */

(10) typedef struct UCosMemPartTag /* µC/OS-II memory pool and block-size */