
## Listing 3.3 Generic state-table event processor implementation (file statebl.c)

```c
#include "statebl.h"
#include <assert.h>

/* StateTable_ctor(StateTable * me,
Tran const * table, uint8_t n_states, uint8_t n_signals,
Tran initial)
{
me->state_table = table;
me->n_states = n_states;
me->n_signals = n_signals;
me->initial = initial;
me->state = n_states; /* initialize state out of range */
/* StateTable_init(StateTable * me) {
(me->initial)(me, (Event *)0); /* top-most initial transition */
assert(me->state < me->n_states); /* the initial tran. must change state */
/* void StateTable_dispatch(StateTable * me, Event const * e) {
void StateTable_dispatch(StateTable * me, Event const * e) {
Tran t;
assert(e->sig < me->n_signals); /* require the signal in range */
t = me->state_table[me->state * me->n_signals + e->sig];
(*t)(me, e); /* execute the transition function */
assert(me->state < me->n_states); /* ensure that state stays in range */
/* void StateTable_empty(StateTable * me, Event const * e) {
void StateTable_empty(StateTable * me, Event const * e) {
(void)me; /* void compiler warning about unused parameter */
(void)e; /* void compiler warning about unused parameter */
}
```

(1) The event processor implementation uses assertions to prevent incorrect execution of the externally defined state machine. Here the standard assertions are used. See Section 6.7.3 in Chapter 6 for the implementation of customizable assertions in C and C++.

- (2) The state table “constructor” initializes the state_table pointer, the table geometry, and the initial transition.

- (3) The state variable is initially set outside the valid range.

- (4) The init() function calls the initial transition via the pointer to transition function.

- (5) The state variable must be in range after the initial transition (see also (3)).

- (6) The signal of the event dispatched to the state machine must be in range.

- (7) The transition function pointer corresponding to the current state and current event is obtained by indexing into the external state table array.

- (8) The transition function is invoked via the pointer to transition function obtained in the previous step.

- (9) The state variable must be in range after the transition.

## 3.4.2 Application-Specific Code

The application-specific part of the implementation provides (1) enumerated signals and states, (2) the state machine structure derived from StateTable that includes all the extended state variables, (3) all the transition functions, and (4) the state table initialized with the pointers to the transition functions. Listing 3.4 shows all these elements.

```c
Listing 3.4 Time bomb state machine implemented using the state-table technique (file bomb2.c)
#include "statebl.h" /* the generic state table event processor */
(1) enum BombSignals { /* all signals for the Bomb FSM */
    UP_SIG,
    DOWN_SIG,
    ARM_SIG,
    TICK_SIG,
(2)     MAX_SIG /* the number of signals */
};
(3) enum BombStates { /* all states for the Bomb FSM */
    SETTING_STATE,
    TIMING_STATE,
(4)     MAX_STATE /* the number of states */
};
(5) typedef struct TickEvtTag {
(6)     Event super; /* derive from the Event structure */
(7)     uint8_t fine_time;          /* the fine 1/10 s counter */
(8)     } TickEvt;
(9) typedef struct Bomb2Tag {
(10)    StateTable super;           /* derive from the Bomb FSM */
(11)    uint8_t timeout;            /* number of StateTable structure */
(12)    uint8_t defuse;             /* * secret defuse code to disarm the bomb */
(13)    uint8_t code;               /* * currently entered code to disarm the bomb */
(14) } Bomb2;
(15) void Bomb2_ctor(Bomb2 *me, uint8_t defuse); /* the 'constructor' */
(16) void Bomb2_initial (Bomb2 *me);             /* the initial transition function */
    void Bomb2_setting_UP   (Bomb2 *me, Event const *e); /* transition function */
    void Bomb2_setting_DOWN(Bomb2 *me, Event const *e); /* transition function */
    void Bomb2_setting_ARM  (Bomb2 *me, Event const *e); /* transition function */
    void Bomb2_setting_UP   (Bomb2 *me, Event const *e); /* transition function */
    void Bomb2_timing_DOWN  (Bomb2 *me, Event const *e); /* transition function */
    void Bomb2_timing_ARM   (Bomb2 *me, Event const *e); /* transition function */
    void Bomb2_timing_TICK  (Bomb2 *me, Event const *e); /* transition function */
#define INIT_TIMEOUT 10
/* Bomb2_ctor(Bomb2 *me, uint8_t defuse) { */
/* state table for Bomb state machine */
void Bomb2_ctor(Bomb2 *me, uint8_t defuse) {
(16) static const Tran Bomb2_state_table[MAX_STATE][MAX_SIG] = {
    (Tran)&Bomb2_setting_UP, (Tran)&Bomb2_setting_DOWN,
    (Tran)&Bomb2_setting_ARM, &StateTable_empty },
    (Tran)&Bomb2_timing_UP, (Tran)&Bomb2_timing_DOWN,
    (Tran)&Bomb2_timing_ARM, (Tran)&Bomb2_timing_TICK }
};
(17) StateTable_ctor(&me->super,
    &bomb2_state_table[0][0], MAX_STATE, MAX_SIG,
(18)     me->defuse = defuse; /* set the secret defuse code */
/* ... */
(19) void Bomb2_initial (Bomb2 *me) {
(20)     me->timeout = INIT_TIMEOUT;
    TRAN(SETTING_STATE);
/* ... */
void Bomb2_setting_UP(Bomb2 *me, Event const *e) {
(void)e; /* avoid compiler warning about unused parameter */
(21)     if (me->timeout < 60) {
        ++me->timeout;
        BSP_display(me->timeout);
    }
}
/*...........................................................*/
void Bomb2_setting_DOWN(Bomb2 *me, Event const *e) {
    (void)e; /* avoid compiler warning about unused parameter */
    if (me->timeout > 1) {
        --me->timeout;
        BSP_display(me->timeout);
    }
}
/*...........................................................*/
void Bomb2_setting_ARM(Bomb2 *me, Event const *e) {
    (void)e; /* avoid compiler warning about unused parameter */
    me->code = 0;
    TRAN(TIMING_STATE); /* transition to 'timing' */
}
/*...........................................................*/
void Bomb2_timing_UP(Bomb2 *me, Event const *e) {
    (void)e; /* avoid compiler warning about unused parameter */
    me->code <<= 1;
    me->code |= 1;
}
/*...........................................................*/
void Bomb2_timing_DOWN(Bomb2 *me, Event const *e) {
    (void)e; /* avoid compiler warning about unused parameter */
    me->code <<= 1;
}
/*...........................................................*/
void Bomb2_timing_ARM(Bomb2 *me, Event const *e) {
    (void)e; /* avoid compiler warning about unused parameter */
    if (me->code == me->defuse) {
        TRAN(SETTING_STATE); /* transition to "setting" */
    }
}
/*...........................................................*/
void Bomb2_timing_TICK(Bomb2 *me, Event const *e) {
    if (((TickEvt const *)e)->fine_time == 0) {
        --me->timeout;
        BSP_display(me->timeout);
        if (me->timeout == 0) {
            BSP_boom(); /* destroy the bomb */
        }
    }
}
```

- (1) Event signals are typically represented as an enumeration.

- (2) The extra enumeration added at the end corresponds to the total number of signals, which you need to know to size the state table array.

- (3) States are also typically represented as an enumeration.

- (4) The extra enumeration added at the end corresponds to the total number of signals, which you need to know to size the state table array.

- (5) The TickEvt structure represents TICK events with the fine_time parameter described in the explanation to Figure 3.2(8).

- (6) The TickEvt structure derives from Event structure, as described in the Sidebar “Single Inheritance in C” in Chapter 1. By convention, I always name the base structure member super.

- (7) The event parameter(s) are added after the member super.

- (8) The Bomb2 structure represents the time-bomb state machine implemented with the state table technique.

- (9) The Bomb2 structure derives from StateTable structure, as described in the Sidebar “Single Inheritance in C” in Chapter 1. By convention, I always name the base structure member super.

- (10-12) The data members timeout, defuse, and code are the extended state variables used in the state diagram shown in Figure 3.2.

- (13) The state machine “constructor” performs just the basic initialization, but does not trigger the initial transition. In C, you need to call the “constructor” explicitly at the beginning of main().

- (14) The initial transition function performs the actions of the initial transition (see Figure 3.2(1)), and initializes the state variable to the default state.

- (15) The transition functions are specified for each implemented state-signal combination. For example, Bomb2_setting_UP() corresponds to transition UP in state “setting.”

- (16) The state table array specifies the structure of the state machine. The table is known and initialized at compile time, so it can be declared const. The table is initialized with the pointers to the Bomb2 transition functions. Typically, you need to explicitly cast these pointers to function on the Tran type because they refer to Bomb2 subclass of StateTable rather than directly to StateTable.

- (17) The state table is passed to the StateTable event processor constructor, along with the dimensions of the table and the initial transition.
