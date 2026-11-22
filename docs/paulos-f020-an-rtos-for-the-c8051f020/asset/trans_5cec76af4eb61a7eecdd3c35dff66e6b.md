

```
#define STAND_ALONE_ISR_16 0 // set to 1 if using this interrupt as a stand alone ISR
#define STAND_ALONE_ISR_17 0 // set to 1 if using this interrupt as a stand alone ISR
#define STAND_ALONE_ISR_18 0 // set to 1 if using this interrupt as a stand alone ISR
#define STAND_ALONE_ISR_19 0 // set to 1 if using this interrupt as a stand alone ISR
#define STAND_ALONE_ISR_20 0 // set to 1 if using this interrupt as a stand alone ISR
#define STAND_ALONE_ISR_21 0 // set to 1 if using this interrupt as a stand alone ISR

/*
****************************************************************************************
*/
#endif
```

## 美国在线 LIGS 大学

目前正在招收交互式在线 BBA、MBA、MSc、DBA 和 PhD 课程：

- 于 2014 年 9 月 30 日前报名，并且
- 学费最高可节省 16%！
- 分 10 期付款 / 2 年
- 交互式在线教育
- 访问 www.ligsuniversity.com 了解更多信息！

![](img/916e12cdc2251a7cd262f5f07fa7bd16_87_0.png)

注意：LIGS 大学未获得美国教育部长列出的任何全国认可的认证机构的认证。更多信息请见此处。

## A.2 PaulOS_F020.h

```
#ifndef PaulOS_F020_H_
#define _PaulOS_F020_H_
/*
********************************************************************************
*
* RTOS KERNEL HEADER FILE
*
* PaulOS_F020.H
*
* For use with PaulOS_F020.C – Co-Operative RTOS written in C based on PaulOS
* by Ing. Paul P. Debono
* for use with the 8051 family of micro-controllers
*
* File : PaulOS_F020.H
* Revision : 10
* Date : Revised for C8051F020 February 2015
* By : Paul P. Debono
*
* B. Eng. (Hons.) Elec.
* University Of Malta
*
********************************************************************************
*/
/*
********************************************************************************
*
* DATA TYPE DEFINITIONS
*
********************************************************************************
*/
typedef unsigned char uchar;
typedef unsigned int uint;
typedef unsigned long ulong;
#include "PaulOS_F020_Parameters.H"

/*
*********************************************************************************************************
*/
/*
*********************************************************************************************************
*                                               FUNCTION PROTOTYPES
*********************************************************************************************************
*
*
*   The following RTOS system calls do not receive any parameters:
*
*/

void OS_DEFER (void); // Stops current task and passes control to next task in queue
void OS_KILL_IT (void); // Kills a task - sets it waiting forever
bit OS_SCHECK (void); // Checks if running task's signal bit is set
void OS_WAITP (void); // Waits for end of task's periodic interval
uchar OS_RUNNING_TASK_ID(void); // Returns the number of the currently executing task

/* The following commands are simply defined as MACROS below
   OS_CPU_IDLE()      Set the microprocessor into a sleep mode (awakes every interrupt)
   OS_CPU_DOWN()      Switch off microprocessor, activated again only by a hardware
                      reset

   OS_PAUSE_RTOS()    Disable RTOS, used in a stand-alone ISR
   OS_RESUME_RTOS()   Re-enable RTOS, used in a stand-alone ISR
*/

/*
* The following RTOS system calls do receive parameters:
* ----------------------------------------------------------------
*/

void OS_INIT_RTOS (uchar blank);// Initialises RTOS variables, parameter is not actually used
void OS_RTOS_GO (uchar prior); // Starts the RTOS running with priorities if required
void OS_SIGNAL_TASK (uchar task); // Signals a task
void OS_WAITI (uchar intnum); // Waits for an event (interrupt) to occur
void OS_WAITT (uint ticks); // Waits for a timeout period given by a defined
                             // number of ticks
void OS_WAITS (uint ticks); // Waits for a signal to arrive within a given number of ticks
void OS_PERIODIC (uint ticks); // Sets task to behave periodically every given number of ticks

void OS_CREATE_TASK (uchar task, uint taskkadd); // Creates a task
void OS_RESUME_TASK (uchar task); // Resumes a task which was previously killed

/* The following commands are simply defines as MACROS below
OS_WAIT_A(M,s,ms) Absolute OS_WAIT() for minutes, seconds and milliseconds
OS_WAITS_A(M,s,ms) Absolute OS_WAITS() for minutes, seconds and milliseconds
OS_PERIODIC_A(M,s,ms) Absolute OS_PERIODIC() for minutes, seconds and milliseconds
*/

/*
********************************************************************************
* RTOS USER DEFINITIONS
********************************************************************************
*/

#define SYSCLOCK 22118400UL // 22.1184 MHz crystal
#define CPU 5120 // set to 8051F020 (denoted by 5120)

/* Stack variable points to the start pointer in hardware stack and */
/* should be defined in Startup_PaulOS_F020.A51 */
```

![](img/916e12cdc2251a7cd262f5f07fa7bd16_90_0.png)

- 面向初等教育的第 1 号 MOC
- 面向 5-12 岁儿童的免费数字学习
- 已覆盖 1500 万名儿童

关于 e-Learning for Kids。e-Learning for Kids 成立于 2004 年，是一个全球非营利基金会，致力于为 5 至 12 岁儿童提供有趣且免费的互联网学习，课程涵盖数学、科学、语言艺术、计算机、健康和环保技能。自 2005 年以来，来自 190 多个国家的 1500 多万名儿童已受益于 EFK 提供的 eLessons。EFK 由来自世界各地的教育和电子学习专家以及商业专业人士组成的全志愿者团队，致力于做出改变。e-Learning for Kids 正在积极寻求资金、志愿者、赞助商和课件开发者，欢迎参与！如需更多信息，请访问 www.e-learningforkids.org

```
extern idata unsigned char MAINSTACK[STACKSIZE];
/*
*********************************************************************************************************
*/
/*
*********************************************************************************************************
*
*                                           RTOS MACROS
*********************************************************************************************************
*/

#define OS_CPU_IDLE()        PCON |=  IDLE   // Sets the microprocessor in idle mode
#define OS_CPU_DOWN()        PCON |=  STOP   // Sets the microprocessor in power-down mode

#if (TICK_TIMER == 0)
#define OS_PAUSE_RTOS()      ET0 = 0
#define OS_RESUME_RTOS()     ET0 = 1
#elif (TICK_TIMER == 1)
#define OS_PAUSE_RTOS()      ET1 = 0
#define OS_RESUME_RTOS()     ET1 = 1
#elif (TICK_TIMER == 2)
#define OS_PAUSE_RTOS()      ET2 = 0
#define OS_RESUME_RTOS()     ET2 = 1
#elif (TICK_TIMER == 3)
#define OS_PAUSE_RTOS()      EIE2 ^=  ET3
#define OS_RESUME_RTOS()     EIE2 |=  ET3
#endif

/*
*********************************************************************************************************
*
*                                       RTOS TIMING DEFINITIONS
*********************************************************************************************************
*/

/*
/* Timers used for this RTOS use the system clock divided by 12 */
/* that is they count up once every 0.542535 micro seconds */
/* For 1 msec, count = SYSCLK/12/1000 = 1843.2 */
/* In theory 1843.2 counts represent 1 msec assuming an
   22.1184 MHz crystal.
*/
#define MSEC10 18432UL
#define CLOCK ((TICKTIME * MSEC10)/10) // i.e. approx. 35 - However respecting the
// condition
#define BASIC_TICK (65535 - CLOCK + 1) // above, max. acceptable TICKTIME = 25 msecs.
// Hence all suitable values are: 1, 2, 4, 5, 8, 10, 20, 25
// For reliable time-dependent results a value of 10 or
// above is recommended depending upon the application

#define NOT_TIMING 0
// An indefinite period of waiting time in the RTOS is given by a value of 0
#define NO_INTERRUPT 0xFF
/*
*********************************************************************************
*/

/*
*********************************************************************************
*
* COMPILE-TIME ERROR TRAPPING
*********************************************************************************
*/

#if (CPU != 5120)
#error Invalid CPU Setting
#endif

#if (NOOPTASKS > 254)
#error Number of tasks is out of range. The ReadyQ can store up to 254 tasks
#endif

#if 0 // set to one if you need the following checks to be done

#if (CPU == 5120) /* C8051F020 SiLabs processor */
#if ((MAINSTACK + STACKSIZE) > 0x100)
#error Internal RAM Space exceeded. Please recheck the MAINSTACK and STACKSIZE definitions
```

