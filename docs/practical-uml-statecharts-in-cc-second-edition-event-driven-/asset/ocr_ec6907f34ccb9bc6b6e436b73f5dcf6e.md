```
```c
case Q_EXIT_SIG: {
    QActive_disarm((QActive *)me);
    BSP_updateScore(0);    /* clear the score on the display */
    return (QState)0;
}
case Q_TIMEOUT_SIG: {
    QActive_arm((QActive *)me, BSP_TICKS_PER_SEC / 2); /* 1/2 sec */
    BSP_drawNString((GAME_SCREEN_WIDTH - 6*9) / 2, 0,
    ("me->blink_ctr == 1) ?
    "Game Over"*
    " ");
    if ((--me->blink_ctr == 0) { /* blinked enough times? */
        Q_TRAN(&Tunnel_demo);
        return (QState)0;
    }
}
return (QState)&Tunnel_active;
}
```
```

+   (1) The time event associated with the active object is armed to expire after the specified number of clock ticks. Usually, arming of the time event occurs in the entry action to a state.

**NOTE**
While arming a time event, you must be careful not to exceed the preconfigured dynamic range of the internal down-counter. The dynamic range is configurable by means of the macro QF_TIMEEVT_CTR_SIZE in the qpn_port.h header file (see Listing 12.2(2)).

+   (2) The time event can be disarmed. The disarming usually occurs in the exit action from a state. At any moment you can also rearm a running timer by calling QActive_arm(), which simply replaces the value of the timer down-counter.

**NOTE**
A QP-nano time event can be easily used as a watchdog timer. You constantly rearm such time event by calling QActive_arm() so that it never expires.

+   (3) After the preprogrammed timeout, the timer generates the Q_TIMEOUT event, which you can handle just like any other event dispatched to the state machine.