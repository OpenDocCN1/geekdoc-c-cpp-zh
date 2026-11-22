**NOTE**

Note that neither `QF_init()` nor `QF_run()` call the `QF_onStartup()` callback to enable interrupts. This is intentional in the uC/OS-II port. As described in Section 3.11 of the MicroC/OS-II book [Labrosse 02], uC/OS-II requires you to start interrupts, including the system clock tick, only after you start multitasking with `OSStart()`. The recommended method is to start interrupts from a uC/OS-II task. The example application located in `<qp>\qp\examples\80x86\ucos2\tcpp1011\app\` illustrates this aspect.

+   (3) The function `QF_stop()` stops the framework. There is nothing you can do to stop uC/OS-II, you simply abort. Therefore the only action is to call the cleanup callback.
+   
+   (4) Under a traditional RTOS, all active object threads execute the same function `task_function()`, which has the structure shown in Figure 6.12(A) in Chapter 6. The task function has the exact signature expected by uC/OS-II. The parameter `pdata` is set to the active object owning the task.
+   
+   (5) The task function sets the `QActive.running` flag to continue the local event loop.
+   
+   (6) The event loop continues as long as the `QActive.running` flag is set.
+   
+   (7-9) These are the three steps of the active object thread (see Listing 7.8 in Chapter 7).
+   
+   (10) After the event loop terminates, the active object is removed from the framework.
+   
+   (11) The task is deleted by the uC/OS-II call `OSTaskDel()`.
+   
+   (12) The first step in starting an active object is creating the event queue by the uC/OS-II call `OSQCreate()`.
+   
+   (13) The queue creation must be successful; otherwise the application cannot continue.
+   
+   (14) The active object's priority is set.
+   
+   (15) The active object is registered with the QF framework.
+   
+   (16) The active object's state machine is initialized.
+   
+   (17) The QF priority is mapped to the uC/OS-II task priority.