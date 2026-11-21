
## A.13 Structures and Unions

Structures are typedef, where allows a single name to represent the structure. The structure type is declared using all uppercase characters with underscore characters used to separate words.

```
typedef struct line {
    int LineStartX;
    int LineStartY;
    int LineEndX;
    int LineEndY;
    int LineColor;
} LINE;
```

```
typedef struct point {
    int PointPosX;
    int PointPosY;
    int PointColor;
} POINT;
```

Structure members start with the same prefix (as shown in the examples above). Member names should start with the name of the structure type (or a portion of it), which makes it clear when pointers are used to reference members of a structure, such as

```
p->LineColor;
```

## A.14 Bibliography

- Babich, Wayne A.
- Software Configuration Management
- Reading, Massachusetts
- Addison-Wesley Publishing Company. 1986
- ISBN 0-201-10161-0

- Long, David W. and Christopher P. Duff
- A Survey of Processes Used in the Development of Firmware for a Multiprocessor Embedded System
- Hewlett-Packard Journal, October 1993, p.59-65

- McConnell, Steve
- Code Complete
- Redmond, Washington
- Microsoft Press, 1993
- ISBN 1-55615-484-4

- Merant, Inc.
- PVCS Version Manager
- 735 SW 158th Avenue
- Beaverton, OR 97006
- (503) 645-1150

- Merant, Inc.
- PVCS Configuration Builder
- 735 SW 158th Avenue
- Beaverton, OR 97006
- (503) 645-1150

## Licensing Policy for μC/OS-II

Even though μC/OS-II is provided in source form, μC/OS-II is not freeware nor is it Open Source software.

### B.1 Colleges and Universities

μC/OS-II source and object code can be freely distributed (to students) by accredited colleges and universities without requiring a license, as long as no commercial application is involved. In other words, no licensing is required if μC/OS-II is used for educational use. Colleges and universities should register their courses by sending a class syllabus and providing a Web link so the class can be added to the Micrium Web site. Please send this information to:

Universities@Micrium.com

### B.2 Commercial Use

You must obtain an Object Code Distribution License to embed μC/OS-II in a commercial product. This is a license to put μC/OS-II in a product that is sold with the intent to make a profit. A license fee is required for such situations, and you need to contact Micrium, Inc., (see below) for pricing.

You must obtain a Source Code Distribution License to distribute μC/OS-II source code. Again, there is a fee for such a license, and you need to contact Micrium, Inc., for pricing.

Licensing@Micrium.com
or
Micrium, Inc.
949 Crestview Circle
Weston, FL 33327-1848
U.S.A.
1-954-217-2036 (Phone)
1-954-217-2037 (Fax)
http://www.Micrium.com

## µC/OS-II Quick Reference

This appendix provides a summary of the services provided by µC/OS-II, assuming that you enabled everything (I didn't want to clutter this reference with conditional compilation statements). Of course, some of the services might not be included in your application, depending on the contents of OS_CFG.H.

The services are listed in the same order as they appear in the chapters:

- Miscellaneous (Kernel Structure)
- Task Management
- Time Management
- Semaphore Management
- Mutual Exclusion Semaphore Management
- Event Flag Management
- Message Mailbox Management
- Message Queue Management
- Memory Management

I also included a Task Assignment Worksheet, which allows you to plan your application by listing your application tasks.

### Miscellaneous

### (Chapter 3)

### Function Prototypes

```
void OSInit(void);
void OSIntEnter(void);
void OSIntExit(void);
void OSSchedLock(void);
void OSSchedUnlock(void);
void OSStart(void);
void OSStatInit(void);
INT16U OSVersion(void);
```

### Macros

```
OS_ENTER_CRITICAL()
OS_EXIT_CRITICAL()
```

### Global Variables

```
INT8S   OSCPUUsage       // CPU usage in percent (%)
INT8U   OSIntNesting     // Interrupt nesting level (0..255)
INT8U   OSLockNesting    // OSSchedLock() nesting level.
BOOLEAN OSRunning        // Flag indicating multitasking running
INT8U   OSTaskCtr        // Number of tasks created
OS_TCB  *OSTCBCur        // Pointer to current task's TCB
OS_TCB  *OSTCBHighRdy    // Pointer to highest priority task's TCB
INT8U   OSTaskCtr        // Number of tasks created
```

### Task Management

### (Chapter 4)

### Function Prototypes

```
INT8U OSTaskChangePrio(INT8U oldprio, INT8U newprio);
INT8U OSTaskCreate(void (*task)(void *pd),
                   void *pdata,
                   OS_STK *ptos,
                   INT8U prio);
INT8U OSTaskCreateExt(void (*task)(void *pd),
                      void *pdata,
                      OS_STK *ptos,
                      INT8U prio,
                      INT16U id,
                      OS_STK *pbos,
                      INT32U stk_size,
                      void *pext,
                      INT16U opt);
INT8U OSTaskDel(INT8U prio);
INT8U OSTaskDelReq(INT8U prio);
INT8U OSTaskResume(INT8U prio);
INT8U OSTaskSuspend(INT8U prio);
INT8U OSTaskStkChk(INT8U prio, OS_STK_DATA *pdata);
INT8U OSTaskQuery(INT8U prio, OS_TCB *pdata);
```

### OSTaskCreateExt() opt Argument

- OS_TASK_OPT_STK_CHK // Enable stack checking for the task
- OS_TASK_OPT_STK_CLR // Clear the stack when the task is created
- OS_TASK_OPT_SAVE_FP // Save Floating-Point registers

### OSTaskDelReq() Return Values

- OS_NO_ERR // The request has been registered
- OS_TASK_NOT_EXIST // The task has been deleted
- OS_TASK_DEL_IDLE // Can't delete the Idle task!
- OS_PRIO_INVALID // Invalid priority

### OSTaskStkChk() Data Structure

```
typedef struct {
    INT32U    OSFree;       // # of free bytes on the stack
    INT32U    OSUsed;       // # of bytes used on the stack
} OS_STK_DATA;
```

### OSTaskQuery() Data Structure

```
typedef struct os_tcb {
    OS_STK         *OSTCBStkPtr;       // Stack Pointer
    void           *OSTCBExtPtr;       // TCB extension pointer
    OS_STK         *OSTCBStkBottom;    // Ptr to bottom of stack
    INT32U         OSTCBStkSize;       // Size of task stack (#elements)
    INT16U         OSTCBOpt;           // Task options
    INT16U         OSTCBId;            // Task ID (0..65535)
    struct os_tcb  *OSTCBNext;         // Pointer to next   TCB
    struct os_tcb  *OSTCBPrev;         // Pointer to previous TCB
    OS_EVENT       *OSTCBEventPtr;     // Pointer to ECB
    void           *OSTCBMsg;          // Message received
    OS_FLAG_NODE   *OSTCBFlagNode;     // Pointer to event flag node
    OS_FLAGS       OSTCBFlagsRdy;      // Event flags that made task ready
    INT16U         OSTCBDly;           // Nbr ticks to delay task or, timeout
    INT8U          OSTCBStat;          // Task status
    INT8U          OSTCBPrio;          // Task priority (0 == highest)
    INT8U          OSTCBX;
    INT8U          OSTCBY;
    INT8U          OSTCBBitX;
    INT8U          OSTCBBitY;
    BOOLEAN        OSTCBDelReq;        // Flag to tell task to delete itself
} OS_TCB;
```

### Time Management

### (Chapter 5)

### Function Prototypes

```
void OSTimeDly(INT16U ticks);
INT8U OSTimeDlyHMSM(INT8U hours,
    INT8U minutes,
    INT8U seconds,
    INT16U milli);
INT8U OSTimeDlyResume(INT8U prio);
INT32U OSTimeGet(void);
void OSTimeSet(INT32U ticks);
void OSTimeTick(void);
```

### Semaphore Management

### (Chapter 7)

![](img/48effe1f78ef38c2e815fdb3029fd137_603_0.png)

### Function Prototypes

```
INT16U    OSSemAccept(OS_EVENT *pevent);

OS_EVENT  *OSSemCreate(INT16U cnt);

OS_EVENT  *OSSemDel(OS_EVENT *pevent, INT8U opt, INT8U *err);

void      OSSemPend(OS_EVENT *pevent, INT16U timeout, INT8U *err);

INT8U     OSSemPost(OS_EVENT *pevent);

INT8U     OSSemQuery(OS_EVENT *pevent, OS_SEM_DATA *pdata);
```

### OSSemDel() opt Argument

- OS_DEL_NO_PEND    // Delete only if no task pending
- OS_DEL_ALWAYS     // Always delete

### OSSemQuery() Data Structure

```
typedef struct {
    INT16U  OSCnt;          // Semaphore count
    INT8U   OSEventTbl[OS_EVENT_TBL_SIZE]; // Wait list
    INT8U   OSEventGrp;
} OS_SEM_DATA;
```
