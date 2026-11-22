
## 9.2.1 Step 1: Requirements

First, you always need to understand what your application is supposed to accomplish. In the case of a simple application, the requirements are conveyed through the problem specification, which for the DPP is as follows.

Five philosophers are gathered around a table with a big plate of spaghetti in the middle (see Figure 9.1). Between each two philosophers is a fork. The spaghetti is so slippery that a philosopher needs two forks to eat it. The life of a philosopher consists of alternate periods of thinking and eating. When a philosopher wants to eat, he tries to acquire forks. If successful in acquiring two forks, he eats for a while, then puts down the forks and continues to think. The key issue is that a finite set of tasks (philosophers) is sharing a finite set of resources (forks), and each resource can be used by only one task at a time. (An alternative Oriental version replaces spaghetti with rice and forks with chopsticks, which perhaps explains better why philosophers need two chopsticks to eat.)

![](img/7492738fd56bd2632c3f3134e0cf0873_480_0.png)

Figure 9.1: The Dining Philosopher Problem.

## 9.2.2 Step 2: Sequence Diagrams

A good starting point in designing any event-driven system is to draw sequence diagrams for the main scenarios (main-use cases) identified from the problem specification. To draw such diagrams, you need to break up your problem into active objects with the main goal of minimizing the coupling among active objects. You seek a partitioning of the problem that avoids resource sharing and requires minimal communication in terms of number and size of exchanged events.

DPP has been specifically conceived to make the philosophers contend for the forks, which are the shared resources in this case. In active object systems, the generic design strategy for handling such shared resources is to encapsulate them inside a dedicated active object and to let that object manage the shared resources for the rest of the system (i.e., instead of directly sharing the resources, the rest of the application shares the dedicated active object). When you apply this strategy to DPP, you will naturally arrive at a dedicated active object to manage the forks. I named this active object Table.

The sequence diagram in Figure 9.2 shows the most representative event exchanges among any two adjacent Philosophers and the Table active objects.

![](img/7492738fd56bd2632c3f3134e0cf0873_481_0.png)

Figure 9.2: The sequence diagram of the DPP application.

- (1) Each Philosopher active object starts in the “thinking” state. Upon the entry to this state, the Philosopher arms a one-shot time event to terminate the thinking.

- (2) The QF framework posts the time event (timer) to Philosopher[m].

- (3) Upon receiving the TIMEOUT event, Philosopher[m] transitions to “hungry” state and posts the HUNGRY(m) event to the Table active object. The parameter of the event tells the Table which Philosopher is getting hungry.

- (4) The Table active object finds out that the forks for Philosopher[m] are available and grants it permission to eat by publishing the EAT(m) event.

- (5) The permission to eat triggers the transition to “eating” in Philosopher[m]. Also, upon the entry to “eating,” the philosopher arms its one-shot time event to terminate the eating.

- (6) The Philosopher[n] receives the TIMEOUT event and behaves exactly as Philosopher[m], that is, transitions to “hungry” and posts HUNGRY(n) event to the Table active object.

- (7) This time the Table active object finds out that the forks for Philosopher[n] are not available, and so it does not grant the permission to eat. Philosopher[n] remains in the “hungry” state.

- (8) The QF framework delivers the timeout for terminating the eating to Philosopher[m]. Upon the exit from “eating,” Philosopher[m] publishes event DONE(m) to inform the application that it is no longer eating.

- (9) The Table active object accounts for free forks and checks whether any direct neighbors of Philosopher[m] are hungry. Table posts event EAT(n) to Philosopher[n].

- (10) The permission to eat triggers the transition to “eating” in Philosopher[n].

## 9.2.3 Step 3: Signals, Events, and Active Objects

Sequence diagrams like Figure 9.2 help you discover events exchanged among active objects. The choice of signals and event parameters is perhaps the most important design decision in any event-driven system. The signals affect the other main application components: events and state machines of the active objects.

In QP, signals are typically enumerated constants and events with parameters are structures derived from the QEvent base structure. Listing 9.1 shows signals and events used in the DPP application. The DPP sample code for the DOS version (in C) is located in the <qp>\qp\examples\80x86\dos\tcpp101\1\dpp\ directory, where <qp> stands for the installation directory you chose to install the accompanying software.

### NOTE

In this section, I describe the platform-independent code of the DPP application. This code is actually identical in all DPP versions, such as the Linux version, µC/OS-II version, Cortex-M3 versions, and the QK version described in Chapter 10.

### Listing 9.1 Signals and events used in the DPP application (file dpp.h)

```
#ifndef dpp.h
#define dpp.h

(1) enum DPP_Signals {
(2)   EAT_SIG = Q_USER_SIG,   /* published by Table to let a philosopher eat */
    DONE_SIG,     /* published by Philosopher when done eating */
    TERMINATE_SIG,  /* published by BSP to terminate the application */
(3)   MAX_PUB_SIG,    /* the last published signal */
    MAX_SIG,
(4)   HUNGRY_SIG,   /* posted directly from hungry Philosopher to Table */
(5)   MAX_SIG,    /* the last signal */
  };

typedef struct TableEvtTag {
(6)   QEvent super;    /* derives from QEvent */
    uint8_t philNum;   /* Philosopher number */
  } TableEvt;

enum { N_PHILO = 5 };   /* number of Philosophers */

(7) void Phil_ctor(void);   /* ctor that instantiates all Philosophers */
(8) void Table_ctor(void);

(9) extern QActive * const AO_Philo[N_PHILO]; /* "opaque" pointers to Philo AOs */
(10) extern QActive * const AO_Table;   /* "opaque" pointer to Table AO */

#endif   /* dpp.h */
```

(1) For smaller applications such as the DPP, I define all signals in one enumeration (rather than in separate enumerations or, worse, as preprocessor #define macros). An enumeration automatically guarantees the uniqueness of signals.

(2) Note that the user signals must start with the offset Q_USER_SIG to avoid overlapping the reserved QEP signals.

- (3) I like to group all the globally published signals at the top of the enumeration, and I use the MAX_PUB_SIG enumeration to automatically keep track of the maximum published signals in the application.

- (4) I decided that the Philosophers will post the HUNGRY event directly to the Table object rather than publicly publish the event (perhaps a Philosopher is "embarrassed" to be hungry, so does not want other Philosophers to know about it). That way, I can demonstrate direct event posting and publish-subscribe mechanisms coexisting in a single application.

- (5) I use the MAX_SIG enumeration to automatically keep track of the total number of signals used in the application.

- (6) Every event with parameters, such as the TableEvt, derives from the QEvent base structure.

I like to keep the code and data structure of every active object strictly encapsulated within its own C-file. For example, all code and data for the active object Table are encapsulated in the file table.c, with the external interface consisting of the function Table_ctor() and the pointer AO_Table.

- (7,8) These functions perform an early initialization of the active objects in the system. They play the role of static "constructors," which in C you need to call explicitly, typically at the beginning of main().

- (9,10) These global pointers represent active objects in the application and are used for posting events directly to active objects. Because the pointers can be initialized at compile time, I like to declare them const so that they can be placed in ROM. The active object pointers are "opaque" because they cannot access the whole active object, but only the part inherited from the QActive structure.

## 9.2.4 Step 4: State Machines

At the application level, you can mostly ignore such aspects of active objects as the separate task contexts or private event queues and view them predominantly as state machines. In fact, your main job in developing your QP application consists of elaborating the state machines of your active objects.

Figure 9.3(A) shows the state machines associated with Philosopher active object, which clearly shows the life cycle consisting of states "thinking," "hungry," and "eating."
