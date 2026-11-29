+   **TC-5(1)** DEBUG is replaced with DBG.

+   **TC-5(2)** In µC/OS-II, all kernel objects have ASCII names after creation. In µC/OS-III, ASCII names are assigned when the object is created.

+   **TC-5(3)** In µC/OS-II, it is necessary to declare the maximum number of kernel objects (number of tasks, number of event flag groups, message queues, etc.) at compile time. In µC/OS-III, all kernel objects are allocated at run time so it is no longer necessary to specify the maximum number of these objects. This feature saves valuable RAM as it is no longer necessary to over allocate objects.

+   **TC-5(4)** In µC/OS-II, event-flag width must be declared at compile time through `OS_FLAG_NBITS`. In µC/OS-III, this is accomplished by defining the width (i.e., number of bits) in `OS_TYPE.H` through the data type `OS_FLAG`. The default is typically 32 bits.

+   **TC-5(5)** µC/OS-III does not provide query services to the application.

+   **TC-5(6)** µC/OS-III does not directly provide “accept” function calls as with µC/OS-II. Instead, OS???Pend() functions provide an option that emulates the “accept” functionality.

+   **TC-5(7)** In µC/OS-II, there are a number of “post” functions. The features offered are now combined in the OS???Post() functions in µC/OS-III.

+   **TC-5(8)** The µC/OS-View feature `OS_TICK_STEP_EN` is not present in µC/OS-III since µC/OS-View is an obsolete product.