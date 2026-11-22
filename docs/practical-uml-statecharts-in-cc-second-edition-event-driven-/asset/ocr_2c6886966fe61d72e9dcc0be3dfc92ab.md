```
/* local objects -------------------------------------------*/
(1) typedef struct ShipTag {
(2) QActive super; /* extend the QActive class */
    uint8_t x;
    uint8_t y;
    uint8_t exp_ctr;
    uint8_t score;
} Ship; /* the Ship active object */
(3) static QState Ship_initial (Ship *me);
(4) static QState Ship_active (Ship *me);
    static QState Ship_parked (Ship *me);
    static QState Ship_flying (Ship *me);
    static QState Ship_exploding(Ship *me);
/* global objects ------------------------------------------*/
(5) Ship AO_Ship;
/* void Ship_ctor(void) {
    Ship *me = &AO_Ship;
(6) QActive_ctor((QActive *)super, (QStateHandler)&Ship_initial);
    me->x = GAME_SHIP_X;
    me->y = GAME_SHIP_Y;
}
/* HSM definition ------------------------------------------*/
QState Ship_initial(Ship *me) {
(7) return Q_TRAN(&Ship_active); /* top-most initial transition */
}
QState Ship_active(Ship *me) {
(8) switch (Q_SIG(me)) {
    case Q_INIT_SIG: { /* nested initial transition */
(9) return Q_TRAN(&Ship_parked);
    }
    case PLAYER_SHIP_MOVE_SIG: {
        me->x = (uint8_t)Q_PAR(me);
(10) me->y = (uint8_t)(((Q_PAR(me) >> 8);
(11) return Q_HANDLED();
    }
(12) }
    return Q_SUPER(&QHsm_top);
}
QState Ship_flying(Ship *me) {
    switch (Q_SIG(me)) {
        case Q_ENTRY_SIG: {
            /* reset the score */
(13) QActive_post((Active *) &AO_Tunnel, SCORE_SIG, me->score);
            return Q_HANDLED();
        }
(14) case TIME_TICK_SIG: {
```