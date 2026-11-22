
## Project Program

### mikroC Pro for PIC

The mikroC Pro for PIC program listing is shown in Figure 7.159 (MIKROC-RTOS2.C). At the beginning of the program, the number of tasks is specified using symbol MaxTsk, and multitasking scheduler file RTOS.C is included in the program.

The main program configures PORTA, PORTB, and PORTD as digital. Timer variable TimerA is set to 4 so that the LED refreshing time can be set to be every 4 ms in Task0. The tasks are then called one after the other and function StartTasks is called to start the tasks and pass control to the multitasking scheduler.

TASK0 refreshes the seven-segment display every 4 ms. Global variable TimerA is loaded with four and is decremented by one every time a timer interrupt is generated. When variable TimerA is <= 0, the display is refreshed. First, the MSD digit is refreshed, followed by the LSD digit by enabling the corresponding digit enable bits. Function call InitTask(0, 1) pushes the return address of Task0 on stack and allocates maximum processing time of 1 ms to TASK0.

TASK1 clears flag Count_Flag so that counting stops, that is, no count is generated when an event occurs. Function call InitTask(1, 1) pushes the return address of Task1 on stack and allocates maximum processing time of 1 ms to TASK1. Note that the following code is used for this task:

```c
while(1)
{
    while(STOP_COUNT == 1); // Wait until STOP_COUNT button is pressed
    Count_Flag = 0; // Clear Count_Flag to stop counting
    SwapTask(); // Return to scheduler (Give up the CPU)
}
```

Note that since 1 ms is allocated to this task, the program will remain here for at least 1 ms if the button is not pressed. A quicker way of checking whether or not the button is pressed would be as in the following code. Here, the button is checked and if it is not pressed, the task releases the CPU by calling to function SwapTask:

```c
while(1)
{
    if(STOP_COUNT == 0)Count_Flag = 0;
    SwapTask(); // Return to scheduler (Give up the CPU)
}
```

TASK2 clears the count by clearing variable Cnt.

TASK3 checks state of the EVENT button (RB0) and increments the event count Cnt when an event is detected and at the same time if the counting is enabled (Count_Flag = 1).

## Dual 7-SEGMENT DISPLAY EVENT COUNTER WITH ROUND-ROBIN MULTITASKING

In this project two common cathode 7-segment LED displays are connected to PORTD of a PIC18F45K22 microcontroller and the microcontroller is operated from an 8 MHz crystal. Digit 1 (right digit) enable pin is connected to port pin RA0 and digit 2 (left digit) enable pin is connected to port pin RA1 of the microcontroller.

The program is an event counter. 3 push-button switches are connected to PORTB as follows:

- RB0 Event push button switch
- RB1 Stop Count push button switch
- RB2 Clear Count push button switch

Events are assumed to occur when RB0 goes from 1 to 0. When an event occurs the variable Cnt is incremented by 1. The Display is refreshed every 5 ms and the count is displayed. Pressing Stop Count button disables the counting. Pressing the Clear Count button clears the count to 0.

This program uses round-robin multitasking algorithm with the modification that the allocated CPU time to each task can be set by the user.

There are 4 tasks in the program:

- TASK0: Refreshes the Display every 5ms
- TASK1: Disables counting
- TASK2: Clears counting to zero
- TASK3: Increments counting when an event is detected

Author: Dogan Ibrahim
Date: October 2013
File: MIKROC-RTOS5.C

```c
/*----------------------------------------
#define MaxTsk 4 // Define number of tasks
#include "RTOS.C" // Include RTOS.C file
----------------------------------------*/
#define DIGIT1 PORTA.RA0 // Display DIGIT1 enable
#define DIGIT2 PORTA.RA1 // Display DIGIT 2 enable
#define EVENT PORTB.RB0 // Event input push button
#define STOP_COUNT PORTB.RB1 // STOP_COUNT push button
#define CLEAR_COUNT PORTB.RB2 // CLEAR_COUNT push button

unsigned char refresh = 0;
unsigned char Count_Flag = 1;
unsigned char Cnt = 0;

// This function finds the bit pattern to be sent to the port to display a number
// on the 7-segment LED. The number is passed in the argument list of the function.
//
```

### Figure 7.159: mikroC Pro for PIC Program.

```c
unsigned char Display(unsigned char no)
{
    unsigned char Pattern;
    unsigned char SEGMENT[] = {0x3F,0x06,0x5B,0x4F,0x66,0x6D,
                               0x7D,0x07,0x7F,0x6F,0x6F};
    Pattern = SEGMENT[no];
    return (Pattern);
}
//
// This task refreshes the 7-segment LEDs every 5 ms
//
void TASK0()
{
    unsigned char Msd, Lsd;

    InitTask(0, 1);        // Allocate max 1 ms to TASK0
    while(1)
    {
        if(TimerA <= 0)    // Time to refresh ?
        {
            TimerA = 4;   // Reload TimerA with 4 ms
            if(refresh == 0)  // Time to refresh MSD digit ?
            {
                refresh = 1;
                DIGIT1 = 0;
                Msd = Cnt / 10;   // MSD digit
                PORTD = Display(Msd); // Send to PORTD
                DIGIT2 = 1;   // Enable digit 2
            }
            else if(refresh == 1)  // Time to refresh LSD digit ?
            {
                refresh = 0;
                DIGIT2 = 0;   // Disable digit 2
                Lsd = Cnt % 10;   // LSD digit
                PORTD = Display(Lsd); // Send to PORTD
                DIGIT1 = 1;   // Enable digit 1
            }
        }
        SwapTask();    // Return to scheduler
    }
}
//
// This task stops the count
//
void TASK1()
{
    InitTask(1, 1);    // Allocate maximum 1 ms to TASK1
    while(1)
    {
        while(STOP_COUNT == 1);       // Wait until button is pressed
        Count_Flag = 0;               // Clear count flag to stop counting
        SwapTask();                     // Return to scheduler
    }
}
```

```c
// This task clears the count
//
//
// void TASK2()
// {
//     InitTask(2, 1);             // Allocate maximum 1 ms to TASK2
//     while(1)
//     {
//         while(CLEAR_COUNT == 1);   // Wait until button is pressed
//         Cnt = 0;                 // Clear Cnt
//         SwapTask();                // Return to scheduler
//     }
// }
```

```c
// This task increments the event counter
//
// void TASK3()
// {
//     InitTask(3, 1);             // Allocate maximum 1 ms to TASK3
//     while(1)
//     {
//         while(EVENT == 1);         // Wait until button press -release
//         while(EVENT == 0);
//         if(Count_Flag == 1)Cnt++;  // Increment Cnt
//         SwapTask();                  // Return to scheduler
//     }
// }
```

```c
// Start of MAIN Program
//
// void main()
// {
//     ANSELA = 0;                  // Configure PORTA as digital
//     ANSELB = 0;                  // Configure PORTB as digital
//     ANSELD = 0;                  // Configure PORTD as digital
//     TRISA = 0;                   // Configure PORTA as outputs
//     TRISB = 7;                   // Configure RB0, RB1, RB2 as input
//     TRISD = 0;                   // Configure PORTD as outputs
// }
```

Figure 7.159
cont'd

```c
DIGIT1 = 0;       // Disable digit 1
DIGIT2 = 0;       // Disable digit 2
TimerA = 4;       // Set TimerA variable to 4ms

TASK0();          // Initialize TASK0
TASK1();          // Initialize TASK1
TASK2();          // Initialize TASK2
TASK3();          // Initialize TASK3
StartTasks();     // Start Tasks
}

Figure 7.159
cont'd
```

## Project 7.19—Stepper Motor Control Projects—Simple Unipolar Motor Drive

This project is about using stepper motors in microcontroller-based systems. This is an introductory project where a stepper motor is driven from a microcontroller.

Before going into the details of the project, it is worthwhile to look at the theory and operation of stepper motors briefly.

Stepper motors are commonly used in printers, disk drives, position control systems, and many more systems where precision position control is required. Stepper motors come in a variety of sizes, shapes, strengths, and precision. There are two basic types of stepper motors: unipolar and bipolar.

### Unipolar Stepper Motors

Unipolar stepper motors have two identical and independent coils with center taps, and having five, six, or eight wires (Figure 7.160).

Unipolar stepper motors can be driven in three modes: One-phase full-step sequencing, two-phase full-step sequencing and two-phase half-step sequencing.

### One-phase Full-step Sequencing

Table 7.20 shows the sequence of sending pulses to the motor. Each cycle consists of four pulses.

### Two-phase Full-step Sequencing

Table 7.21 shows the sequence of sending pulses to the motor. The torque produced is higher in this mode of operation.
