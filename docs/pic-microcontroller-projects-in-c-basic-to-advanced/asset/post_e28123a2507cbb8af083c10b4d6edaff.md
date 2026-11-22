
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

TASK2 clears flag Count_Flag so that counting stops, that is, no count is generated when an event occurs.

TASK3 clears the count by clearing variable Cnt.

TASK4 checks the state of the EVENT button (RB0). This button is normally at logic 1. When the button is pressed, it goes to logic 0 and is back at logic 1 when the button is released. It is important that we generate only one count when the button is pressed and released. This task initially sets variable Sbutton to 1 when an event occurs (EVENT = 0) and also when the counting is enabled (Count_Flag = 1). At this point, the button is in the pressed state, and we have to wait until the button is released before incrementing the count; otherwise, the count increment while the button is kept pressed. The following program code detects when the button is pressed and then it increments the count only when the button is released:

```c
if(EVENT == 0 && Count_Flag == 1) Sbutton = 1;
if(EVENT == 1 && Sbutton == 1 && Count_Flag == 1)
{
    Cnt++;
    Sbutton = 0;
}
```

## Project 2—Using Round-Robin Multitasking With Variable CPU Time Allocation

In this project, we will be developing and using a round robin-type multitasking software with variable CPU time allocation. The software, called RTOS.C, can be included in multitasking programs. Each task is allocated maximum processing time selected by the user. The scheduler terminates a task when this time is reached, or when the task voluntarily gives-up CPU time by calling a function. The scheduler is interrupt driven and activates the tasks in order.

Each task in the user program is organized as a C function, running forever in a loop. The first thing that a task does is to call scheduler function InitTask, which saves the task return address in an array called TStack. In addition, the maximum allocated duration of each task (in milliseconds) is also stored in array TTime. The program counter of a PIC18F microcontroller is 24 bits wide and is stored in three 8-bit stack registers TOSL, TOSH, and TOSU after a function call or an interrupt (Figure 7.157). These registers are accessed by the scheduler during the saving and restoring of task return addresses.

Figure 7.158 shows the program listing of the multitasking scheduler. In an application, the main program initially calls all the tasks in turn so that their return addresses can be saved. Then, function StartTasks is called. This function calls to SetUpTmrInt in order to configure timer TMR0 so that timer interrupts can be

![](img/1211a917271e756b4192a7e17be95088_590_0.png)

generated every millisecond for the scheduler. In addition, the return address of Task 0 is pushed onto the stack and a RETURN is executed so that task execution starts from Task 0. At the core of the scheduler, we have the timer ISR. The ISR determines the next task to run and performs the necessary context switching. The following operations are carried out within the ISR:

- Timer register TMR0 is reloaded for 1-ms interrupts.
- Current CPU registers W, STATUS, and BSR are saved.
- If the allocated duration of current task has not expired, then timer interrupts are re-enabled and the ISR passes control back to the same task with no context changing.
- Otherwise, the return address of the current task is saved in array TStack.
- Task number of the next task is determined, and its return address is pushed onto processor stack.
- CPU registers W, STATUS, and BSR of the next task are restored.
- Timer interrupts are reenabled, and the ISR passes the CPU control to the next task.

Three timer registers called TimerA, TimerB, and TimerC are decremented every millisecond inside the ISR, and these registers can be used in task timing applications.

### Project Description

This project is the same as the previous project where a two-digit seven-segment LED is used with four tasks:

Task 1 (REFRESH_COUNT): This task refreshes the seven-segment LEDs every 3 ms and displays the current count.

Task 2 (EVENT): This is the event counter task. An event is assumed to occur when a push-button switch goes from logic 1 to logic 0.

Task 3 (CLEAR_COUNT): This task clears the count. A 1–0 transition of a push-button switch clears the count.

Task 4 (STOP_COUNT): This task stops the count. A 1–0 transition of a push-button switch clears the count.

The block diagram of the project is as shown in Figure 7.153.

### Project Hardware

The circuit diagram of the project is as given in Figure 7.154.

## Figure 7.158: Scheduler (RTOS.C) Program Listing.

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
