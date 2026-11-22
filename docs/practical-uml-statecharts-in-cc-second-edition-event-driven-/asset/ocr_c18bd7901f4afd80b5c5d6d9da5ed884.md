+   (3) I like to group all the globally published signals at the top of the enumeration, and I use the MAX_PUB_SIG enumeration to automatically keep track of the maximum published signals in the application.

+   (4) I decided that the Philosophers will post the HUNGRY event directly to the Table object rather than publicly publish the event (perhaps a Philosopher is "embarrassed" to be hungry, so does not want other Philosophers to know about it). That way, I can demonstrate direct event posting and publish-subscribe mechanisms coexisting in a single application.

+   (5) I use the MAX_SIG enumeration to automatically keep track of the total number of signals used in the application.

+   (6) Every event with parameters, such as the TableEvt, derives from the QEvent base structure.

I like to keep the code and data structure of every active object strictly encapsulated within its own C-file. For example, all code and data for the active object Table are encapsulated in the file table.c, with the external interface consisting of the function Table_ctor() and the pointer AO_Table.

+   (7,8) These functions perform an early initialization of the active objects in the system. They play the role of static "constructors," which in C you need to call explicitly, typically at the beginning of main().

+   (9,10) These global pointers represent active objects in the application and are used for posting events directly to active objects. Because the pointers can be initialized at compile time, I like to declare them const so that they can be placed in ROM. The active object pointers are "opaque" because they cannot access the whole active object, but only the part inherited from the QActive structure.

# 9.2.4 Step 4: State Machines

At the application level, you can mostly ignore such aspects of active objects as the separate task contexts or private event queues and view them predominantly as state machines. In fact, your main job in developing your QP application consists of elaborating the state machines of your active objects.

Figure 9.3(A) shows the state machines associated with Philosopher active object, which clearly shows the life cycle consisting of states "thinking," "hungry," and "eating."