
### 2.3.1 OS_INIT_RTOS(0)

This system command must be the **first** command to be issued in the main program in order to initialise the RTOS variables and parameters. It is called from the main program and takes an unsigned char parameter just for the sake of keeping the same format as that used in the previous basic PaulOS RTOS. The parameter as such is not used in the OS_INIT_RTOS function, and is therefore normally given a value of zero. An example of the syntax used for this command is:

```
OS_INIT_RTOS(0);
```

which would initialise all the required RTOS system parameters.

This system command performs the following operations:

- Clears the external memory area which is going to be used to store the stack of each task.
- Sets up the Interrupt Enable registers, depending on the TICK_TIMER parameter set in the parameter header file.
- Selects edge triggering on the external interrupts. This can be amended if a different triggering is required by changing directly the default initialisation in the RTOS source code listing found in Appendix A or by re-setting the correct triggering mode after having initialised the RTOS so as to override the default value. This is done by setting the correct bit value for IT0 and IT1 residing in the TCON SFR.
- Loads the Ready Queue with the main idle task number, so that initially only the main task will execute.
- Initialises all tasks as being not waiting for a timeout.
- Sets up the Stack Pointer (SP) variable of each task to point to the correct location in the stack area of the particular task. The stack pointer, initially, is made to point to an offset of 14 bytes above the base of the stack [(MAIN_STACK – 1) + NOOFPUSHES + 2] since NOOFPUSHES in this case is 13. The first 13 locations would initially all contain a zero. This is done so as to ensure that when the first RET instruction is executed after transferring the stack from external RAM on to the internal RAM, the SP would be pointing correctly to the address of the task to be started. This is seen in the QSHFT routine, where before the last RET instruction, there is the Pop_Bank0_Reg macro which effectively pops 13 registers. The RET instruction would then read the correct address to jump to from the next 2 locations.

### 2.3.2 OS_CREATE_TASK(Task No, Task Name)

This system command is used in the main program for each task to be created. It takes two parameters, namely the task number (the first task is normally numbered as task 0), and the task address, which in the C environment, would simply be the name of the procedure or function. An example of the syntax used for this command is:

```
OS_CREATE_TASK(0, MotorOn);
```

This would create a task, numbered 0 which would refer to the MotorOn( ) procedure or function.

This system command performs the following operations:

- Places the task number in the next available location in Ready Queue, meaning that this task is ready to execute. The location pointer in Ready Queue is referred to as READYQTOP in the program, and is incremented every time this command is issued.
- Loads the address of the start of the task at the bottom of the stack area in external ram allocated to this task. The SP for this task would have been already saved, by the INIT_RTOS command, pointing to an offset 13 bytes above this, so as to compensate for the pops.

### 2.3.3 OS_RTOS_GO(Priority)

This system command is used only ONCE in the main program, when the RTOS would be required to start supervising the processes. It takes one Priority bit parameter.

The Priority bit parameter (0 or 1) if set to 1, implies that those tasks placed in the Ready Queue (meaning those tasks which are ready to execute, just waiting for the currently running task to give up its place, would be sorted in descending order before the RTOS selects the next task to run. A task number of 0 is taken to mean by this RTOS as the highest priority task, and would obviously be given preference during the sorting. The main( ) task or function is automatically given the highest task number (thus meaning the lowest priority) by this RTOS, so as all the other tasks in the Ready Queue would be sorted above it.

An example of the syntax used for this command is:

```
OS_RTOS_GO(1);
```

This would start the RTOS ticking with priority enabled. The tick time interval is determined by the parameter TICKTIME set in the parameters header file (say 1ms, 5ms or 10ms). This value would then become the basic reference unit for other system commands which use any timeout parameter.

The RTOS would also be required to execute 'ready-tasks' sorting prior to any task change, since the priority parameter was set to 1.

Depending on which timer is being used to generate the ticktime, this system command performs the following operations:

- Loads the variable DELAY (LO and HI bytes), with the number of BASIC_TICKS required to obtain the required ticktime delay.
- Sets the PRIORITY bit according to the priority parameter supplied.
- Loads the reload values of the tick timer in use with the calculated value in order to obtain the required delay between timer overflow interrupts. The value used depends on the crystal frequency used on the board. Stores the reference time signal parameter in GOPARAM and TICKCOUNT.
- Starts the timer.
- Enables interrupts.
- Sets the timer overflow interrupt flag, thus causing the first interrupt immediately, and hence the timer counter registers are then loaded with the correct values in the timer ISR.

If the system is using a different clock setting, the values would be adjusted accordingly by the RTOS.

![](img/916e12cdc2251a7cd262f5f07fa7bd16_51_0.png)

### 2.3.4 OS_RUNNING_TASK_ID()

This system command is used by a task to get the number of the task itself. It returns an unsigned character (1 byte) value and the same task continues to run after executing this system command.

An example of the syntax used for this command is:

```
X = OS_RUNNING_TASK_ID(); /* where X would be an unsigned character */
```

### 2.3.5 OS_SCHEK()

This system command is used by a task to test whether there was any signal sent to it by some other task.

- It returns a bit value of:
  - 0 if Signal is not present
  - 1 if Signal is present
- If the signal was present, the signal flag (bit) is also cleared before returning to the calling task. The same task continues to run, irrespective of the returned value.

An example of the syntax used for this command is:

```
X = OS_SCHEK(); /* where X would be a bit-type variable */
```

or one may use it as in the following example to test the presence of the signal bit:

```
if (OS_SCHEK() == 1)
{
/* do these instructions if a signal was present */
}
```

### 2.3.6 OS_SIGNAL_TASK(Task No)

This system command is used by a task to send a signal to another task. If the other task was already waiting for a signal, then the other task is placed in the Ready Queue and its waiting for signal flag is cleared. The task issuing the OS_SIGNAL_TASK command continues to run, irrespective of whether the called task was waiting or not waiting for the signal. If we need to halt the task after the OS_SIGNAL_TASK command to give way to other tasks, we must use the OS_DEFER() system command after the OS_SIGNAL_TASK command.

This system command performs the following operations:

- It first checks whether the called task was already waiting for a signal.
- If the called or signalled (the intended destination task of the signal) task was not waiting, it sets its waiting for signal (SIGW) flag and exits to continue the same task.
- If the signalled task was already waiting, it places the called task in the Ready Queue and it clears both the waiting for signal (SIGW) and the signal present (SIGS) flags.
- It also sets a flag (TINQFLAG) to indicate that a new task has been placed in the Ready Queue. This flag is used by the RTOS_TIMER_INT routine (every half a millisecond) in order to be able to decide whether there has to be a task change. It then exits the routine to continue the same task.

An example of the syntax used for this command is:

```
OS_SIGNAL_TASK(1); // send a signal to task number 1
OS_DEFER(); // give CPU time to other tasks, if necessary
```

### 2.3.7 OS_PERIODIC(Ticks) or OS_PERIODIC_A(min, sec, msec)

This command initialises the task so as to make it repeat periodically every certain number of ticks. This number is given as a parameter in the command. It is used at the beginning of a task, outside of the endless loop, as shown in the next sub-section 2.3.8. An example of its usage is also given in that same sub-section.

The command OS_PERIODIC_A(min, sec, msec) is a macro which makes the command OS_PERIODIC(ticks) more user-friendly. It is explained in section 2.3.14.

We now deal with the commands that do perform a voluntary (co-operative) change of task:

### 2.3.8 OS_WAITP()

This command sets the task waiting for the preset periodic interval (set previously by the OS_PERIODIC(ticks) command. The task goes into a waiting state and the next ready task takes over.

If the interval has already passed when this command is executed, then the task would continue to execute. This is not normally the case, and only happens when there is a programming logic or algorithm mistake, since it would generally mean that the task is actually taking longer to execute than the requested periodic interval between executions.
