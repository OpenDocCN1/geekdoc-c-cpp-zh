
### Reminder state pattern
(Continued)
- intent and problems, 211-212
- sample code
  - file reminder.c
  - implementation, 214-218
  - REMINDER_EXE, output solution generation, 213

### Ring buffer
- 645, 648-649, 654, 664
- events, 644
- queue, FIFO, 644

### Root Directory op
- 4

### Run-to-completion (RTC)
- 48, 484, 612, 645, 655, 663-664
- kernel, 308, 331, 612, 645
  - asynchronous preemption, 488-491
  - asynchronous preemption scenario, 492-493
  - interrupt processing, 503-506
  - nonblocking, 487
  - preemptive kernel, 498-499
  - QK.c source file, 511-514
  - QK.h header file, 498-503
  - QK_sched.c source file, 506-511
  - source code organization, 496-498
  - stack multitasking, 486-487
  - synchronous preemption, 487-489
  - synchronous preemption scenario, 491-492
  - and traditional preemptive kernels, 494-496
- model, 67-68

## S

### Scheduler
- 263, 274-276, 284
- built-in "vanilla", 313

### Semaphores
- 260, 270, 291, 305

### Sequential pseudocode
- 271

### Ship active object
- implementation in QP-nano, 622-626

### Ship structure, state-handler functions
- 39-41, 43-48

### Single event-loop
- 258

### Software bus
- 281

### licenses
- copyright notice, 682
- terms and conditions, 681-684
- warranty, 681-684

### tracing
- macro Q_SPY, 314
- QS, 307-308, 314

### tracing concepts
- data transmission mechanism, 544
- host-resident, 543
- last-is-best policy, 543
- target-resident, 543-544
- timestamping, 544

### tracing techniques
- 304
- printf() statements, 303

### Spaghetti code
- 65, 265

### Standard state machine implementations
- C++ exception handling, 145
- entry and exit actions, 146
- generic state machine interface concurrency model, 105-106
- events, 106-108
- guards and choice pseudostates, 145-146
- nested switch statement advantages and disadvantages, 112-113
- implementation techniques, 108-112
- variations, 113
- object-oriented state design pattern
  - advantages and disadvantages, 130-131
  - implementation techniques, 125-130
  - UML class, 124-125
  - variations, 131-132
- pointers to functions, role of, 144-145
- QEP FSM event processor advantages, 142-143
- application-specific code, 137-142
- files implementing, 134-137
- state-handler function, 132-134
- structure, 133
- variations disadvantages, 143-144
- state table
  - advantages, 122-123
  - generic event processor, 114-118
  - one-dimensional, 124
  - techniques, 118-122
  - two-dimensional, 113-114
  - variations, 123
- time-bomb state machine, 102-103

### State-based solution
- 65

### State-handler functions
- AO_Ship, 624
- final(), 210
- generic(), 210
- QActive_defer(), 227-228
- QActive_post(), 626
- QActive_recall(), 226, 228
- QHsm_lup(), 626, 639
- QState, 638
- QStateHandler, 638
- Ship_active(), 626
- Ship_flying(), 626
- Ship_initial(), 624
- specific(), 210
- state-handler, 624
- TServer_idle(), 228
- typedef, 638
- UltimateHook_specific(), 210

### State machines
- 311, 326, 328
- functions, 639
- QHsm_dispatch(), 639
- QHsm_init(), 639
- QHsm_top(), 639
- initialization
  - constructor, 42-43
  - Quickstart application, 50-52
  - top-most initial transition, 42-43
- macro
  - Q_HANDLED(), 639
  - Q_IGNORED(), 639
  - Q_PAR(), 639
  - Q_SIG(), 639
  - Q_SUPER(), 640
  - Q_TRAN(), 640
- QFsm_nonhierarchical, 312
- QHsm hierarchical, 312, 316
- types
  - hierarchical, 637
  - nonhierarchical, 637
  - UML-compliant, 312

### States
- basic machine concepts, 59-68
- diagram comparison of, 61-62
- event-driven programming, 63
- keyboard
  - behavior of, 60
  - UML state diagram with, 78
- machines, 63-64
- patterns
  - deferred event, 219-230
  - definition, 205
  - essential elements, 204
  - orthogonal component, 230-244
  - reminder, 211-219
  - summary of, 205
  - transition to history, 244-251
  - ultimate hook, 205-211
- qualitative aspects and quantitative aspects, 65
- roles in, 79
- transformational programming, 63
- transition
  - guard g (), 79

### State table
- generic event processor
  - event structure, 116-122
  - secure code, 115-117
  - state machines, 114-115
- implementing state machines advantages, 122-123
- one-dimensional, 124
- state machines, 114-115
- techniques, 118-122
- two-dimensional, 113-114
- variations, 123

### Stellaris EV-LM3S811 evaluation kit
- 3-4
- ARM Cortex-M3, 4
- sample code for, 9

### Structure
- active object, 616, 621-622, 631
- QActiveCB, 616, 644
- ActiveCB, 616, 631

### System clock tick
- 293-294
- jitter in, 293
- QF_tick(Function), 293

## T

### Table active object
- DPP application termination, 460
- event queues sizing, 478-479
- Linux, 476
- sequence diagrams, 448-449
- state machines, 452-457
- system initialization and DPP application startup, 458
- "vanilla" kernel on Cortex-M3, 468
- "vanilla" kernel on DOS, 465

### Tail index in native QF active object queue
- 364-365

### Task control block (TCB)
- 259

### Task-level interrupt locking
- 635

### task-level response
- 261-262, 273, 276

### Tasks/threads
- 259

### Telelogic rhapsody design automation tool
- 273

### Thread-local storage (TLS) definition
- 518
- QActive_start() function, 514
- QK port testing, 536-539
  - support in QK, 519-520
  - uses of, 515
- thread_routine() static function, 439-440

### Time-bomb state machine
- FSM technique, 138-144
- implementation techniques, 102-103
- nested switch statement, 108-113
- object-oriented state design pattern, 124-132
- source code, 104-105
- state templates, 114-124

### Timers
- 191
- disarm() operation, 292
- postEvery(), 292
- postIn(), 292
- QEvent, 292
- QTimeEvt, 292
- rearm() operation, 292

### signals
- BSP_TICKS_PER_SEC, 674
- Q_ENTRY, 626
- Q_EXIT(), 626
- Q_INIT(), 626

### Tools
- borland C/C++ compiler, 4
- Borland Turbo C++-1.01, 8
- IAR EWARM, 9

### Traffic lights controller
- 666-667

## U

### Transition to History state pattern
- intent and problems, 245
- sample code
  - consequences, 250-251
  - (file history.c)
  - implementation, 247-250
  - HISTORY_EXE, output generation, 246
- known uses, 251
- solutions, 245

### Turbo C++ 1.01 compiler
- 614, 629-630

### Ultimate Hook state pattern
- consequences, 211
- intent and problems, 205
- sample code
  - (file hook.c)
  - implementation, 208-211
  - HOOK_EXE, output generation, 208
- solutions, 206-207
- template method OO design, 211

### Unified Modeling Language (UML)
- 685-686, 690
- internal transitions
  - ANY_KEY event, 78
  - semantics of, 165, 170, 669-670
- sequence diagram, 17-18
- specification, 190
- statecharts, transition D, 90
- state machines, 68-69, 668
  - actions and transitions, 67
  - architectural decay, 65
  - behavior in, 69, 95-96
  - diagrams and flowcharts, 61-63
  - elaborating composite states, 94-95
  - entry and exit actions, 75-77
  - event-action paradigm, 56-59
  - event deferral, 83
  - event-driven programming, 55-56
  - events, 66-67, 82-83
  - extended machines, 63-64
  - finalization of, 96
  - guard conditions, 64-66
  - hierarchically nested states, 69-71
  - housekeeping, 92-93
  - high-level design code, 85
  - if-else constructs, 55
  - inheritance, 71-73
  - internal transitions, 77-78
  - limitations of, 86-87
  - Liskov substitution principle, 73-74
  - local and external transitions, 81-82
  - orthogonal regions, 74-75
  - problem specification, 91-92
  - pseudostates, 83-85
  - run-to-completion execution model, 67-68
  - scanning for, 93-94
  - semantics of, 87-91
  - state variable, value of, 60
  - toaster oven state machine with, 76
  - transition execution sequence, 78-81
- state machines and event-driven programming
  - DOS version (in C), 7-8
  - installation directory, 4
  - main() function, 11-16
- state machines semantics
  - DIGIT_D case, 95
  - operand2 equals..., 92
  - operand1 operator, 92
  - printf(), 87
  - qhashstc., 91
  - QHMST_EXE, 87-88, 90
  - transition G, 89
- UNIX-like platforms, 16

## V

### "Vanilla" kernel low-power sleep modes in QF
- 384

### Variable scheduler
- 309-310

### Variables
- 65

### Visual basic calculator
- CE (Cancel Entry) button, 57
- before crash and after crash, 57
- current context, 58-59
- DecimalFlag, 58, 65-66
- entering_the_fractional_, part_of_a_number, 66
- qpEventVtable.exe, 56, 58
- event-handler paradigm, 59
- event-handler procedure, 58
- global variables
  - LastInput, 58
  - NumOps, 58
  - operator events, 58
  - OpFlag, 58
  - priori, 66
- problems with, 56-57

### VisualSTATE engine
- 266

## W

### Wait-for-interrupt (WFI)
- callback function, 419

## Z

### Zero-copy event queues in active object
- 312, 329, 333, 341, 347, 387
