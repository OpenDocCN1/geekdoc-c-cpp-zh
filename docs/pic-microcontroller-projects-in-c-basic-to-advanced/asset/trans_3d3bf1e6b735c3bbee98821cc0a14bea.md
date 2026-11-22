

## Figure 7.156

```c
{
    if(STOP_COUNT == 0)Count_Flag = 0;    // Clear count flag to stop counting
}
```

```c
// This task clears the count
void TASK3()
{
    if(CLEAR_COUNT == 0)Cnt = 0;    // Clear the count to 0
}
```

```c
// This task increments the event counter
void TASK4()
{
    if(EVENT == 0 && Count_Flag == 1) Sbutton = 1;    // if event and counting enabled
    if(EVENT == 1 && Sbutton == 1 && Count_Flag == 1)    // if event has been removed
    {
        Cnt++;
        Sbutton = 0;    // Increment count
    }
}
```

```c
// Start of MAIN Program
void main()
{
    ANSELA = 0;    // Configure PORTA as digital
    ANSELB = 0;    // Configure PORTB as digital
    ANSELD = 0;    // Configure PORTD as digital
    TRISA = 0;     // Configure PORTA as outputs
    TRISB = 7;     // Configure RB0, RB1, RB2 as input
    TRISD = 0;     // Configure PORTD as outputs

    DIGIT1 = 0;    // Disable digit 1
    DIGIT2 = 0;    // Disable digit 2

    // Set Timer0 to interrupt at every millisecond

    TOCON = 0xC5;    // Configure TOCON register
    TMR0L = 225;     // Load TMR0L register
    INTCON = 0xA0;   // Enable Timer0 Interrupts

    // Start of multitasking loop
    while(1)
    {
        switch(state)
        {
        case 1:
            TASK1();
            state = 2;
            break;
        case 2:
            TASK2();
            state = 3;
            break;
        case 3:
            TASK3();
            state = 4;
            break;
        case 4:
            TASK4();
            state = 1;
            break;
        }
    }
}
// Do TASK1
// Next task is TASK2
// Do TASK2
// Next task is TASK3
// Do TASK3
// Next task is TASK4
// Do TASK4
// Next task is TASK1
```

TASK2 清除标志 Count_Flag，因此计数停止，即发生事件时不会产生计数。

TASK3 通过清除变量 Cnt 来清除计数。

TASK4 检查 EVENT 按钮（RB0）的状态。该按钮通常处于逻辑 1 状态。当按钮被按下时，它变为逻辑 0，并在按钮释放后恢复为逻辑 1。重要的是，我们只在按钮按下并释放时产生一个计数。当发生事件（EVENT = 0）且计数使能（Count_Flag = 1）时，该任务最初将变量 Sbutton 设置为 1。此时，按钮处于按下状态，我们必须等待按钮释放后再递增计数；否则，如果按钮保持按下状态，计数会持续递增。以下程序代码检测按钮何时被按下，并且仅在按钮释放时才递增计数：

```c
if(EVENT == 0 && Count_Flag == 1) Sbutton = 1;
if(EVENT == 1 && Sbutton == 1 && Count_Flag == 1)
{
    Cnt++;
    Sbutton = 0;
}
```

## 项目 2—使用带有可变 CPU 时间分配的轮询多任务

在本项目中，我们将开发和使用一种带有可变 CPU 时间分配的轮询类型多任务软件。该软件名为 RTOS.C，可以包含在多任务程序中。每个任务分配由用户选择的最大处理时间。当达到此时间，或者任务通过调用函数自动放弃 CPU 时间时，调度器会终止该任务。调度器由中断驱动，并按顺序激活任务。

用户程序中的每个任务都组织为一个 C 函数，在循环中永久运行。任务首先要做的是调用调度器函数 InitTask，该函数将任务返回地址保存在名为 TStack 的数组中。此外，每个任务的最大分配持续时间（以毫秒为单位）也存储在数组 TTime 中。PIC18F 微控制器的程序计数器宽 24 位，在函数调用或中断后存储在三个 8 位堆栈寄存器 TOSL、TOSH 和 TOSU 中（图 7.157）。调度器在保存和恢复任务返回地址期间访问这些寄存器。

图 7.158 显示了多任务调度器的程序清单。在应用程序中，主程序最初按顺序调用所有任务，以便保存它们的返回地址。然后，调用函数 StartTasks。该函数调用 SetUpTmrInt 以配置定时器 TMR0，以便定时器中断可以

![](img/1211a917271e756b4192a7e17be95088_590_0.png)

每毫秒为调度器产生一次中断。此外，任务 0 的返回地址被压入堆栈并执行 RETURN，以便任务执行从任务 0 开始。在调度器的核心，我们有定时器 ISR。ISR 确定下一个要运行的任务并执行必要的上下文切换。ISR 内执行以下操作：

- 定时器寄存器 TMR0 重新加载以用于 1 毫秒中断。
- 保存当前 CPU 寄存器 W、STATUS 和 BSR。
- 如果当前任务的分配持续时间未到期，则重新启用定时器中断，并且 ISR 将控制权交回给同一任务，不进行上下文切换。
- 否则，将当前任务的返回地址保存在数组 TStack 中。
- 确定下一个任务的任务编号，并将其返回地址压入处理器堆栈。
- 恢复下一个任务的 CPU 寄存器 W、STATUS 和 BSR。
- 重新启用定时器中断，并且 ISR 将 CPU 控制权交给下一个任务。

三个名为 TimerA、TimerB 和 TimerC 的定时器寄存器在 ISR 内每毫秒递减一次，这些寄存器可用于任务定时应用。

### 项目描述

本项目与之前的项目相同，使用两位七段 LED 并配有四个任务：

任务 1（REFRESH_COUNT）：该任务每 3 毫秒刷新一次七段 LED 并显示当前计数。

任务 2（EVENT）：这是事件计数器任务。当推按开关从逻辑 1 变为逻辑 0 时，假设发生一个事件。

任务 3（CLEAR_COUNT）：该任务清除计数。推按开关的 1–0 跳变清除计数。

任务 4（STOP_COUNT）：该任务停止计数。推按开关的 1–0 跳变清除计数。

项目的框图如图 7.153 所示。

### 项目硬件

项目的电路图如图 7.154 所示。

## 图 7.158：调度器 (RTOS.C) 程序清单。

```c
#pragma disablecontextsaving
#define freq 8                // Clock frequency
#define Prescale 64           // Timer prescaler
#define T 1000                // 1000 us (1 ms) timer
#define Timervalue 256-((T*freq/(4*Prescale)))
#define StopTask while(1){Swapp = 1; INTCON.F2 = 1;}
#define SwapTask (Swapp = 1; INTCON.F2 = 1;)
unsigned char TMR0 = Timervalue;
unsigned char Temp, Wreg, Tstatus, Tbsr, Swapp = 0;
unsigned char Saved[MaxTsk][3];
unsigned char TaskNumber = 0;
unsigned char Count[MaxTsk][4];
unsigned int TCount[MaxTsk];
unsigned int TTime[MaxTsk];
signed char TimerA, TimerB, TimerC;

// The program jumps here every 1 ms
void interrupt()
{
  TMR0L = TMR0;               // Reload timer register
  TimerA--;
  TimerB--;                   // Two general purpose timers
  TimerC--;

  Wreg = WREG; Tstatus = STATUS; Tbsr = BSR;   // Get current context

  TCount[TaskNumber]++;
  if((Swapp == 1) || (TCount[TaskNumber] >= TTime[TaskNumber]))
  {
    TCount[TaskNumber] = 0;
    if(Swapp == 1)Swapp = 0;

    Saved[TaskNumber][0] = Wreg;   Saved[TaskNumber][1] = Tstatus;
    Saved[TaskNumber][2] = Tbsr;

    // Save return address of current task
    TStack[TaskNumber][0] = TOSL;   TStack[TaskNumber][1] = TOSH;
    TStack[TaskNumber][2] = TOSU;
    asm POP

    // Get next task, and save its return address on TOS
    TaskNumber++;
    if(TaskNumber > MaxTsk - 1)TaskNumber = 0;
    asm PUSH
    Temp = TStack[TaskNumber][0];   TOSL = Temp;
    Temp = TStack[TaskNumber][1];   TOSH = Temp;
    Temp = TStack[TaskNumber][2];   TOSU = Temp;

//
// Restore task registers and return from interrupt
//
INTCON = 0x20;
Temp = Saved[TaskNumber][1]; BSR = Saved[TaskNumber][2];
WREG = Saved[TaskNumber][0]; STATUS = Temp;
}
else
{
INTCON = 0x20; WREG = Wreg;
BSR = Tbsr; STATUS = Tstatus;
}
asm retfie 0
}
//
// Set up Timer0 Interrupts every 100 microseconds
//
void SetUpTmrInt(void)
{
TOCON = 0xC5; // Prescaler = 64
TMR0L = TMR0;
INTCON = 0xA0;
}
//
// Store tasks return addresses on stack
//
void initTask(unsigned char TaskNo, unsigned int t)
{
TStack[TaskNo][0] = TOSL; TStack[TaskNo][1] = TOSH;
TStack[TaskNo][2] = TOSU; TTime[TaskNo] = t;
asm POP
}
//
// Start tasks
//
void StartTasks(void)
{
SetUpTmrInt();
Temp = TStack[0][0]; TOSL = Temp;
Temp = TStack[0][1]; TOSH = Temp;
Temp = TStack[0][2]; TOSU = Temp;
asm RETURN
}
```

