```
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
        +me->timeout;
        BSP_display(me->timeout);
```