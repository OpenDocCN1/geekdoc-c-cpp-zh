
```
PBPSTACK EQU 0 ; set to 1 if compact reentrant is used.
PBPSTACKTOP EQU 0FFFFH+1; set top of stack to highest location+1.
;
; -------------------------------------------------
;
; Page Definition for Using the Compact Model with 64 KByte xdata RAM
;
; The following EQU statements define the xdata page used for pdata
; variables. The EQU PPAGE must conform with the PPAGE control used
; in the linker invocation.
;
PPAGEENABLE EQU 0 ; set to 1 if pdata object are used.
;
PPAGE EQU 0 ; define PPAGE number.
;
PPAGE_SFR DATA 0A0H ; SFR that supplies uppermost address byte
; (most 8051 variants use P2 as uppermost address byte)
;
; -------------------------------------------------
;
```

```
; Standard SFR Symbols
ACC DATA 0E0H
B DATA 0F0H
SP DATA 81H
DPL DATA 82H
DPH DATA 83H
```

```
NAME ?C_STARTUP
?C_C51STARTUP SEGMENT CODE
?STACK SEGMENT IDATA
#include "PaulOS_F020_Parameters.h"
RSEG ?STACK
MAINSTACK: DS STACKSIZE
EXTRN CODE (?C_START)
PUBLIC ?C_STARTUP
PUBLIC MAINSTACK
```

```
CSEG AT 0

?C_STARTUP:   LJMP   STARTUP1

              RSEG   ?C_C51STARTUP

STARTUP1:

IF IDATALEN <> 0
    MOV   R0,#IDATALEN - 1
    CLR   A
IDATALOOP:    MOV   @R0,A
    DJNZ  R0,IDATALOOP
ENDIF

IF XDATALEN <> 0
    MOV   DPTR,#XDATASTART
    MOV   R7,#LOW (XDATALEN)
    IF (LOW (XDATALEN)) <> 0
        MOV R6,#(HIGH (XDATALEN)) + 1
    ELSE
        MOV   R6,#HIGH (XDATALEN)
    ENDIF
    CLR   A
XDATALOOP:    MOVX  @DPTR,A
    INC   DPTR
    DJNZ  R7,XDATALOOP
    DJNZ  R6,XDATALOOP
ENDIF

IF PPAGEENABLE <> 0
    MOV   PPAGE_SFR,#PPAGE
ENDIF

IF PDATALEN <> 0
    MOV   R0,#LOW (PDATASTART)
    MOV   R7,#LOW (PDATALEN)
    CLR   A
PDATALOOP:    MOVX  @R0,A
    INC   R0
    DJNZ  R7,PDATALOOP
ENDIF
```

```
IF IBSTACK <> 0
EXTRN DATA (?C_IBP)
    MOV ?C_IBP,#LOW IBSTACKTOP
ENDIF

IF XBSTACK <> 0
EXTRN DATA (?C_XBP)
    MOV ?C_XBP,#HIGH XBSTACKTOP
    MOV ?C_XBP+1,#LOW XBSTACKTOP
ENDIF

IF PBSTACK <> 0
EXTRN DATA (?C_PBP)
    MOV ?C_PBP,#LOW PBSTACKTOP
ENDIF

    MOV SP,#?STACK-1

; This code is required if you use L51_BANK.A51 with Banking Mode 4
```

![](img/916e12cdc2251a7cd262f5f07fa7bd16_103_0.png)

## Empowering People. Improving Business.

BI Norwegian Business School is one of Europe's largest business schools welcoming more than 20,000 students. Our programmes provide a stimulating and multi-cultural learning environment with an international outlook ultimately providing students with professional skills to meet the increasing needs of businesses. BI offers four different two-year, full-time Master of Science (MSc) programmes that are taught entirely in English and have been designed to provide professional skills to meet the increasing need of businesses. The MSc programmes provide a stimulating and multi-cultural learning environment to give you the best platform to launch into your career.

- MSc in Business
- MSc in Financial Economics
- MSc in Strategic Marketing Management
- MSc in Leadership and Organisational Psychology

www.bi.edu/master

```
; EXTRN CODE (?B_SWITCHO)
;
CALL ?B_SWITCHO ; init bank mechanism to code bank 0
LJMP ?C_START

END
```

## A.4 PaulOS_F020.c

```
/*
********************************************************************************
* PaulOS_F020.c RTOS KERNEL SOURCE CODE
*
* Co-Operative RTOS written in C by Ing. Paul P. Debono:
* -----------------------------------------------------------------------------
*
* For use with the Silicon Labs C8051F020 family of micro-controllers
*
* Notes:
*
* Timer to use for the RTOS ticks is user selectable: Timer 0, 1, 2, or 3
*
* Assign the correct values to 'TICK_TIMER', 'CPU', 'MAINSTACK'
* and 'NOOFTASKS' in PaulOS_F020.H
*
* If it is noticed that timing parameters are not being met well – the system's TICKTIME
* can be modified by changing the value 'TICKTIME' in PaulOS_F020.H – please adhere to the
* conditions mentioned in PaulOS_F020.H
*
* File : PaulOS_F020.C
* Revision : 10
* Date : FEBRUARY 2015
* By : Paul P. Debono
*
* University Of Malta
*
********************************************************************************
*/
```

```
/*
****************************************************************************************
*
*                               INCLUDES
****************************************************************************************
*/

#include "C8051F020.h"       /* special function registers definitions for the C8051F020 */
#include "PaulOS_F020.h"     /* RTOS system calls definitions */
```

```
/*
****************************************************************************************
*
*                               STRUCTURE DEFINITIONS
****************************************************************************************
*/

struct task_param
{
    uchar stackptr;
    uchar flags;
    uchar intnum;
    uint  timeout;
    uint  interval_count;
    uint  interval_reload;
    char  stack[STACKSIZE];
};

struct task_param xdata task[NOOFTASKS + 1];
```

```
/*
****************************************************************************************
*
*                               GLOBAL VARIABLES
****************************************************************************************
*/

bit   bdata IntFlag;        // Flag indicating a task waiting for an interrupt was found
bit   bdata TmrQFlag;       // Flag indicating that a task timed out
bit   bdata Priority;       // Flag indicating whether priority is enabled or disabled
```

```
uchar data * ReadyQTop; // Address of last ready task
uchar data Running; // Number of current task
uchar data ReadyQ[NOOFTASKS + 2]; // Queue stack for tasks ready to run

/*
********************************************************************
*/
/*
********************************************************************
* FUNCTION DEFINITIONS
********************************************************************
*/
/*
********************************************************************
*
* Function name: OS_INIT_RTOS
*
* Function type: Initialisation System call
```

![](img/916e12cdc2251a7cd262f5f07fa7bd16_106_0.png)

## Need help with your dissertation?

Get in-depth feedback & advice from experts in your topic area. Find out what you can do to improve the quality of your dissertation!

Go to www.helpyourassignment.co.uk for more info

```
*
* Description : This system call initialises the RTOS variables, task SPs and enables any
*               required interrupts
*
*
* Arguments   : 0   parameter required but not used here,
*               just to keep compatibility with the other basic PaulOS command
*
*
* Returns     : None
*
****************************************************************************************
*/

void OS_INIT_RTOS(uchar TickTimer)
{
   uchar xdata i,j;

   TickTimer = TickTimer;

/* parameter not used here, just to keep compatibility with basic PaulOS */

#if (TICK_TIMER == 0)
   #message "Using Timer 0 as the tick timer"  // compile time message
   IE  &= 0x7F;
   IE  |= 0x02;      /* Set up 8051 IE register, using timer 0 */
   IP  = 0x02;       /* Assign scheduler interrupt high priority */

#elif (TICK_TIMER == 1)
   #message "Using Timer 1 as the tick timer"
   IE  &= 0x7F;
   IE  |= 0x08;      /* Set up 8051 IE register, using timer 1 */
   IP  = 0x08;       /* Assign scheduler interrupt high priority */

#elif (TICK_TIMER == 2)
   #message "Using Timer 2 as the tick timer"
   IE  &= 0x7F;
   IP  = 0x20;       /* Set up 8051 IE register, using timer 2 */
   IP  = 0x20;       /* Assign scheduler interrupt high priority */

#elif (TICK_TIMER == 3)
   #message "Using Timer 3 as the tick timer"
   EIE2 |= 0x01;     /* Set up 8051 IE register, using timer 3 */
   EIP2 = 0x01;      /* Assign scheduler interrupt high priority */

#endif
```

```
Running = IDLE_TASK;    /* Set idle task as the running task */
for (i = 0; i < NOOFTASKS; i++)
{
    task[i].timeout = NOT_TIMING;        /* Initialise task timeouts,      */
    task[i].intnum = NO_INTERRUPT;       /* not waiting for any interrupt. */
    task[i].interval_count = NOT_TIMING; /* periodic interval count        */
    task[i].interval_reload = NOT_TIMING; /* and reload variables.         */
    ReadyQ[i] = IDLE_TASK;               /* Fill the READY queue with      */
}                                        /* with the idle task             */
ReadyQ[NOOFTASKS] = IDLE_TASK;
ReadyQ[NOOFTASKS + 1] = IDLE_TASK;
ReadyQTop = ReadyQ;                      /* Pointer to last task made to point to */
/* base of the queue. */

for (i = 0; i < NOOFTASKS + 1; i++)
{
    task[i].stackptr = MAINSTACK + 2;    /* Initialise task SP values      */
    task[i].flags = 0;                   /* Initialise task status bytes   */
    for(j=0; j<STACKSIZE; j++) task[i].stack[j] = 0; /* clear all ext. stack area */
}
}
```

```
/*
********************************************************************************
*/
```

```
/*
********************************************************************************
*
* Function name: OS_CREATE_TASK
*
* Function type: Initialisation System call
*
* Description  : This system call is used in the main program for each task to be created
                 for use in the application.
*
* Arguments    : task Represents the task number (1st task is numbered as 0).
*
*
* taskAdd      Represents the task's start address, which in the C
               environment, would simply be the name of the procedure
```
