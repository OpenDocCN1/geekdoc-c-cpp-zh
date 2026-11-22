(8) The Bomb4 structure represents the time bomb state machine implemented with the QEP event processor.

(9) The Bomb4 structure derives from QFsm structure, as described in the sidebar “Single Inheritance in C” in Chapter 1. By convention, I always name the base structure member super.

(10-12) The data members timeout, defuse, and code are the extended state variables used in the state diagram shown in Figure 3.2.

(13) The state machine “constructor” performs just the basic initialization but does not trigger the initial transition. In C, you need to call the “constructor” explicitly at the beginning of main().

(14) The initial transition function performs the actions of the initial transition (see Figure 3.1(1)), and initializes the state variable to the default state.

(15,16) The state-handler functions are specified for each state.

(17) The constructor of the Bomb4 state machine is responsible for invoking the constructor of the base structure QFsm_ctor(), which requires the initial pseudostate handler.

(18) The Bomb4 constructor can also initialize any extended state variables.

(19) The initial transition initializes the me->timeout extended state variable, as prescribed in the diagram in Figure 3.2(1).

(20) The initial transition designates “setting” as the default state by means of the Q_TRAN() macro returned to the event processor (file qep.h).

(21) This state-handler function corresponds to the state “setting.”

(22) Each state-handler function is typically structured as a switch statement that discriminates based on the signal of the event.

(23) Each event is handled in a separate case labeled with the enumerated signal of the event.

(24) A guard condition is coded as an if statement.

(25) After handling of an event, the state-handler function returns Q_HANDLED() to the event processor.