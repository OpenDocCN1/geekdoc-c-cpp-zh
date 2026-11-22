# Listing 1.6 State-handler functions for states “active” and “flying” in ship.c

```
(1) QState Ship_active(Ship *me, QEvent const *e) {
(2)   switch (e->sig) {
(3)     case Q_ENTRY_SIG: { /* nested initial transition */
(4)       /* any actions associated with the initial transition */
(5)       return Q_TRAN(&Ship_parked);
(6)     }
(7)     case PLAYER_SHIP_MOVE_SIG: {
(8)       me->x = (ObjectPosEvt const *)e)->x;
(9)       me->y = (ObjectPosEvt const *)e)->y;
(10)      return Q_HANDLED();
(11)    }
(12)    return Q_SUPER(&QHsm_top); /* return the superstate */
(13)  }
(14)  /*....................................................*/
(15) QState Ship_flying(Ship *me, QEvent const *e) {
(16)  switch (e->sig) {
      case Q_ENTRY_SIG: {
        ScoreEvt *sev;
        /* reset the score */
        me->score = 0;
        sev = Q_NEW(ScoreEvt, SCORE_SIG);
        sev->score = me->score;
        QACTIVE_POST(AO_Tunnel, (QEvent *)sev);
        return Q_HANDLED();
      }
      case TIME_TICK_SIG: { /* tell the Tunnel to draw the Ship and test for hits */
        ObjectImageEvt *oe = Q_NEW(ObjectImageEvt, SHIP_IMG_SIG);
        oe->x = me->x;
        oe->y = me->y;
        oe->bmp = SHIP_BMP;
        QACTIVE_POST(AO_Tunnel, (QEvent *)oe);
        ++me->score; /* increment the score for surviving another tick */
        if ((me->score % 10) == 0) { /* is the score "round"? */
          ScoreEvt *sev = Q_NEW(ScoreEvt, SCORE_SIG);
          sev->score = me->score;
          QACTIVE_POST(AO_Tunnel, (QEvent *)sev);
        }
        return Q_HANDLED();
      }
      case PLAYER_TRIGGER_SIG: { /* trigger the Missile */
        ObjectPosEvt *ope = Q_NEW(ObjectPosEvt, MISSILE_FIRE_SIG);
        ope->x = me->x;
        ope->y = me->y + SHIP_HEIGHT - 1;
      }
    }
  }
```