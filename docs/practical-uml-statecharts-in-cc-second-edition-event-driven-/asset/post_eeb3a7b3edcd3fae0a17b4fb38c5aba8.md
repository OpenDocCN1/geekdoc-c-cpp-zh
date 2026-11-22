
- (15) I sprinkled the state machine with calls to the function BSP_busyDelay() to artificially prolong the RTC processing. The function BSP_busyDelay() busy-waits in a counted loop, whereas you can adjust the number of iterations of this loop from the command line or through a debugger. This technique lets me increase the probability of various preemptions and thus helps me use the DPP application for stress-testing various QP ports.

- (16,18,19) The Table state machine extensively uses assertions to monitor correct execution of the DPP application. For example, in line (19) both forks of a philosopher who just finished eating must be used.

- (17) The output to the screen is a BSP (board support package) operation. The different BSPs implement this operation differently, but the code of the Table state machine does not need to change.

- (20,21) It is possible that the Table active object publishes two events in a single RTC step.

- (22) Upon receiving the TERMINATE event, the Table active object calls QF_stop() to stop QF and return to the underlying operating system.

The Philosopher active objects bring no essentially new techniques, so I don't reproduce the listing of the philo.c file here. The only interesting aspect of philosophers that I'd like to mention is that all five philosopher active objects are instances of the same active object class. The philosopher state machine also uses a few assertions to monitor correct execution of the application according to the problem specification.

## 9.2.5 Step 5: Initializing and Starting the Application

Most of the system initialization and application startup can be written in a platform-independent way. In other words, you can use essentially the same main() function for the DPP application with many QP ports.

Typically, you start all your active objects from main(). The signature of the QActive_start() function forces you to make several important decisions about each active object upon startup. First, you need to decide the relative priorities of the active objects. Second, you need to decide the size of the event queues you preallocate for each active object. The correct size of the queue is actually related to the priority, as I discuss in the upcoming Section 9.4. Third, in some QF ports, you need to give each active object a separate stack, which also needs to be preallocated adequately. And finally, you need to decide the order in which you start your active objects.

The order of starting active objects becomes important when you use an OS or RTOS, in which a spawned thread starts to run immediately, possibly preempting the `main()` thread from which you launch your application. This could cause problems if, for example, the newly created active object attempts to post an event directly to another active object that has not been yet created. Such a situation does not occur in DPP, but if it is an issue for you, you can try to lock the scheduler until all active objects are started. You can then unlock the scheduler in the `QF_onStartup()` callback, which is invoked right before QF takes over control. Some RTOSs (e.g., µC/OS-II) allow you to defer the start of multitasking until after you start active objects. Another alternative is to start active objects from within other active objects, but this design increases coupling because the active object that serves as the launch pad must know the priorities, queue sizes, and stack sizes for all active objects to be started.

Listing 9.3 Initializing and starting the DPP application (file main.c)

```c
#include "qp_port.h"
#include "dpp.h"
#include "bsp.h"

/* Local-scope objects -------------------------------------------------------*/
(1) static QEvent const *l_tableQueueSto[N_PHILO];
(2) static QEvent const *l_philoQueueSto[N_PHILO][N_PHILO];
(3) static QSubscrSto l_subscrSto[MAX_PUB_SIG];

(4) static union SmallEvent {
(5)     void *min_size;
        TableEvt te;
(6) } /* other event types to go into this pool */
(7) l_smlPoolSto[2*N_PHILO]; /* storage for the small event pool */

/*..........................................................................*/
int main(int argc, char *argv[]) {
    uint8_t n;

(8)   Philo_ctor();    /* instantiate all Philosopher active objects */
(9)   Table_ctor();    /* instantiate the Table active object */

(10)  BSP_init(argc, argv);    /* initialize the Board Support Package */

(11)  QF_init();    /* initialize the framework and the underlying RT kernel */

(12)  QF_psInit(l_subscrSto, Q_DIM(l_subscrSto)); /* init publish-subscribe */
(13)   QF_poolInit(l_smallPoolSto, sizeof(l_smallPoolSto), sizeof(l_smallPoolSto[0]));   /* initialize event pools... */
(14)   for (n = 0U; n < N_PHILO; ++n) {   /* start the active objects... */
       QActive_start(AO_Philo[n], (uint8_t)(n + 1),
           l_smallQueueSto[n], Q_DIM(l_smallQueueSto[n]),   /* no private stack */
           (QEvent *)0);
   }
(15)   QActive_start(AO_Table, (uint8_t)(N_PHILO + 1),
       l_tableQueueSto, Q_DIM(l_tableQueueSto),   /* no private stack */
       (QEvent *)0);
(16)   QF_run();    /* run the QF application */
       return 0;
   }
```

- (1,2) The memory buffers for all event queues are statically allocated.
- (3) The memory space for subscriber lists is also statically allocated. The MAX_PUB_SIG enumeration comes in handy here.
- (4) The union SmallEvent contains all events that are served by the "small" event pool.
- (5) The union contains a pointer-size member to make sure that the union size will be at least that big.
- (6) You add all events that you want to be served from this event pool.
- (7) The memory buffer for the "small" event pool is statically allocated.
- (8,9) The main() function starts with calling all static "constructors" (see Listing 9.1 (7-8)). This step is not necessary in C++.
- (10) The target board is initialized.
- (11) QF is initialized together with the underlying OS/RTOS.
- (12) The publish-subscribe mechanism is initialized. You don't need to call QF_psInit() if your application does not use publish-subscribe.
- (13) Up to three event pools can be initialized by calling QF_poolInit() up to three times. The subsequent calls must be made in the order of increasing block sizes of the event pools. You don't need to call `QF_poolInit()` if your application does not use dynamic events.
- (14,15) All active objects are started using the “opaque” active object pointers (see Listing 9.1(9-10)). In this particular example, the active objects are started without private stacks. However, some RTOSs, such as µC/OS-II, require preallocating stacks for all active objects.
- (16) The control is transferred to QF to run the application. `QF_run()` might never return.

## 9.2.6 Step 6: Gracefully Terminating the Application

Terminating an application is not really a big concern in embedded systems because embedded programs almost never have a need to terminate gracefully. The job of a typical embedded system is never finished, and most embedded software runs forever or until the power is removed, whichever comes first.

**NOTE**

You still need to carefully design and test the fail-safe mechanism triggered by a CPU exception or assertion violation in your embedded system. However, such a situation represents a catastrophic shutdown, followed perhaps by a reset. The subject of this section is the graceful termination, which is part of the normal application life cycle.

However, in desktop programs, or when embedded applications run on top of a general-purpose operating system, such as Linux, Windows, or DOS, the shutdown of a QP application becomes important. The problem is that to terminate *gracefully*, the application must clean up all resources allocated by the application during its lifetime. Such a shutdown is always application-specific and cannot be preprogrammed generally at the framework level.

The DPP application uses the following mechanism to shut down: When the user decides to terminate the application, the global TERMINATE event is published. In DPP, only the Table active object subscribes to this event (Listing 9.2(13)), but in general all active objects that need to clean up anything before exiting should subscribe to the TERMINATE event. The last subscriber, which is typically the lowest-priority
