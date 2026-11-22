output file, 589–590
script qspy.m, 591–593
QSPY host applications,
581–582
installing, 582–583
invoking, 585–587
for Linux, 584
with MinGW, 584
with Visual C++, 2005, 584
QS target component
application-specific, trace
records, 578–580
dictionary, trace records,
574–578
generation of,
561–562
global on/off filter, 562–564
local filter, 564–566
porting and configuring,
580–581
QS critical section, 560–561
QS data protocol, 566–569
QS platform-independent
header files, 554–560
QS source code
organization, 552–553
trace buffer, 569–574
quantum spy software-tracing
system, 544–550
examples for, 545–547
human-readable trace
output, 547–550
software tracing concepts for,
542–544
Event-handler functions, 263
onAO(), onB(), and onC(), 272
Event loop, 263
Event pool, 285
Events
GREEN_TOUT, 666
PEDS_WAITING, 666–669,
671
posting, types, 218
Q_TIMEOUT, 669
Q_TIMEOUT_SIG, 644

EV-LM3S811 board, 5–7
LMI FTDI debugger, 9
OLED display of, 6
Extended context switch
asynchronous preemptions,
520
coprocessor registers, 521
QK extended scheduler
implementation, 522–524
Extended state machines, 67
if or else, 65
key_count, 63–64
key_count == 0, 64
Shift, Ctrl, and Alt keys, 66
F
Fine granularity library, 318
Finite state machine (FSM),
59–60, 101
graphical representation in, 61
First-in, first-out (FIFO) policy,
218, 612
Flash programming process,
Debug button, 10
Floating point coprocessor
(FPU), 524
"Fly 'n' Shoot-type" game, 286,
315, 328, 330
active objects
mine components, 29–31
missile active object, 21–23
ship active object, 24–26
tunnel active object, 27–28
BSP_init(), 14
code, 8
coding hierarchical state
machines
ship data structure, 39–41
state-handler function,
43–48
state machine initialization,
42–43
comparison with, 50–52
constant Q_USER_SIG, 35
demo mode, 5–6
design of, 16–20

DESTROYED_MINE(score)
event, 20
in DOS version for, 4, 6, 8–9,
15–16
Esc key, 7–8
event-driven application
design, 17
events, 32–36, 620–622
generating, posting, and
publishing events,
36–38
structure ObjectPostEvt, 35
execution model
operating system and
real-time operating
system, 50
platform, vanilla, 46–49
QK portable kernel,
49–50
fire missile in, 5
game h. file, 33–34
game over screen, 5–6
HIT_MINE(score) event,
20, 23
HIT_WALL event, 20, 23
ISR_ADC(), 38
ISR_SysTick(), 38
loading into, 10
Luminary Micro Quickstart
application, 3
main.c file, 11–12
main() function, 11
MAX_PUB_SIG constant, 14
me-score data member, 26
in Microsoft Windows, 7
Mine
bitmap, 19
object, 30
type of, 4, 6
events DISABLED(mine_id)
MINE_DISARMED,
event, 28, 30
MINE_HIT(x, y, bmp)
event, 19
event, 19
MINE_PLANT(x, y) event, 30
Mine2 state machine
diagram, 31