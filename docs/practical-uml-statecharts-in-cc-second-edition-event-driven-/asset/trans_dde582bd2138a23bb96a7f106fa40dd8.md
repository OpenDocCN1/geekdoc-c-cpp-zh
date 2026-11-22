

QHSMSTT.EXE discussed in this chapter can precisely “answer” virtually all your questions regarding the semantics of state machine execution.

Statecharts were first invented as a visual formalism; therefore, they are heavily biased toward graphical representation. However, it is important to distinguish the underlying concept of the HSM from the graphical notation. It is also important to distinguish between statecharts and flowcharts.

Designing effective UML state machines is not trivial and, as with most designs, typically requires incremental, iterative process. Reuse does not come automatically, but you must actively look for it. Chapter 5 presents a mini-catalog of proven, effective state machine designs called state patterns.

## 标准状态机实现

> 专家是指在某个狭窄领域里犯过所有可能犯过的错误的人。
> ——尼尔斯·玻尔

This chapter discusses standard state machine implementation techniques, which you can find in the literature or in the working code. They are mostly applicable to the traditional nonhierarchical extended finite state machines (FSMs) because hardly any standard implementations of hierarchical state machines (HSMs) are intended for manual coding.¹

Typical implementations of state machines in high-level programming languages, such as C or C++, include:

- The nested switch statement
- The state table
- The object-oriented State design pattern
- Other techniques that are often a combination of the above

¹ Design automation tools often use standard state machine implementation techniques to generate code for hierarchical state machines. The resulting code, however, is typically intended not for manual maintenance but rather to be regenerated every time you change the state diagram inside the tool.

### 3.1 The Time-Bomb Example

To focus the discussion and allow meaningful comparisons, in all following state machine implementation techniques I'll use the same time-bomb example. As shown Figure 3.1, the time bomb has a control panel with an LCD that shows the current value of the timeout and three buttons: UP, DOWN, and ARM. The user begins with setting up the time bomb using the UP and DOWN buttons to adjust the timeout in one-second steps. Once the desired timeout is selected, the user can arm the bomb by pressing the ARM button. When armed, the bomb starts decrementing the timeout every second and explodes when the timeout reaches zero. An additional safety feature is the option to defuse an armed bomb by entering a secret code. The secret defuse code is a certain combination of the UP and DOWN buttons terminated with the ARM button press. Of course, the defuse code must be correctly entered before the bomb times out.

![](img/7492738fd56bd2632c3f3134e0cf0873_135_0.png)

Figure 3.1: Time bomb controller user interface.

Figure 3.2 shows FSM that models the time-bomb behavior. The following explanation section illuminates the interesting points.

- (1) The initial transition initializes the me->timeout extended state variable and enters the "setting" state.
- (2) If the timeout is below the 60-second limit, the internal transition UP in state "setting" increments the me->timeout variable and displays it on the LCD.
- (3) If the timeout is above the 1 second limit, the internal transition DOWN in state "setting" decrements the me->timeout variable and displays it on the LCD.
- (4) The transition ARM to state "timing" clears the me->code extended state variable to make sure that the code for defusing the bomb is wiped clean before entering the "timing" state.
- (5) The internal transition UP in state “timing” shifts the me->code variable and inserts the 1-bit into the least-significant-bit position.
- (6) The internal transition DOWN in state “timing” just shifts the me->code variable and leaves the least-significant-bit at zero.
- (7) If the entered defuse code me->code matches exactly the secret code me->defuse given to the bomb in the constructor, the transition ARM to state “setting” disarms the ticking bomb. Note that the “setting” state does not handle the TICK event, which means that TICK is ignored in this state.
- (8) The handling of the most important TICK event in state “timing” is the most complex. To make the time-bomb example a little more interesting, I decided to generate the TICK event 10 times per second and to include an event parameter fine_time with the TICK event. The fine_time parameter contains the fractional part of a second in 1/10 s increments, so it cycles through 0, 1, ..., 9 and back to 0. The guard [e->fine_time == 0] checks for the full-second rollover condition, at which time the me->timeout variable is decremented and displayed on the LCD.
- (9) The choice pseudostate is evaluated only if the first segment of the TICK transition fires. If the me->timeout variable is zero, the transition segment is executed that calls the BSP_boom() function to trigger the destruction of the bomb (transition to the final state).
- (10) Otherwise the choice pseudostate selects the transition back to “timing.”

![](img/7492738fd56bd2632c3f3134e0cf0873_136_0.png)

Figure 3.2: UML state diagram representing the time-bomb state machine.

### 3.1.1 Executing the Example Code

Every state machine implementation technique described in this chapter comes with the complete source code for the time-bomb example and the precompiled executable program. The C version of the code is located in the directory <qpc>/qpc/examples\80x86\dos\tcpp11\bomb\, whereas the C++ version is found in <qpc>/qpcpp\examples\80x86\dos\tcpp101\bomb\.

The executable program for each coding technique is a simple console application compiled with the free Turbo C++ 1.01 compiler (see Section 1.1 in Chapter 1). The Turbo C++ project files are included with the application source code. Figure 3.3 shows an example run of the time-bomb application.

![](img/7492738fd56bd2632c3f3134e0cf0873_137_0.png)

Figure 3.3: Time-bomb example running in the Turbo C++ IDE.

### NOTE

Because all the examples in this chapter are simple console applications, they can easily be compiled with just about any C/C++ compiler for your favorite desktop workstation, including Linux.² The code accompanying this book provides the project files for the legacy Turbo C++ 1.01 compiler — the same one that I’ve used in Chapter 1. You can run the generated executables in any variant of Windows.

You generate events by pressing appropriate keys on the keyboard (see the legend of recognized keypresses at the top of the output window in Figure 3.3). The time bomb responds by pressing every event it receives (the TICK event is represented as T) as well as every update to the LCD, which is shown in square brackets. The application terminates automatically when the bomb explodes. You can also quit the program at any time by pressing the Esc key.

### 3.2 A Generic State Machine Interface

The majority of published state machine code presents state machines intimately intertwined with a specific concurrency model and a particular event-passing method. For example, embedded systems engineers³ often present their state machines inside polling loops or interrupt service routines (ISRs) that extract events and event parameters directly from hardware registers or global variables. GUI programmers are typically more disciplined in this respect because the GUI system already provides a consistent interface, but then again GUI programmers seldom use state machines, as demonstrated in the Visual Basic Calculator example in Chapter 2.

However, it is far better to separate the state machine code from a particular concurrency model and to provide a flexible and uniform way of passing events with arbitrary parameters. Therefore, implementations in this chapter use a simple and

² The Linux platform requires slightly different techniques for interacting with the console, but the state machine code can be exactly the same. ³ Judging by 20 years of articles (1988–2008) published on the subject in Embedded Systems Design magazine (formerly Embedded Systems Programming).

