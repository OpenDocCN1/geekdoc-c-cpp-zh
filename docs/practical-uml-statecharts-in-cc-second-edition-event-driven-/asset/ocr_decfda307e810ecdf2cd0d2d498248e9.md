As shown in Figure 1.10(B), such nesting of structures always aligns the data member super at the beginning of every instance of the derived structure, which is actually guaranteed by the C standard. Specifically, WG14/N1124 Section 6.7.2.1.13 says: "... A pointer to a structure object, suitably converted, points to its initial member. There may be unnamed padding within a structure object, but not at its beginning" (ISO/IEC 9899:TC2). The alignment lets you treat a pointer to the derived ScoreEvt structure as a pointer to the QEvent base structure. All this is legal, portable, and guaranteed by the C standard. Consequently, you can always safely pass a pointer to ScoreEvt to any C function that expects a pointer to QEvent. (To be strictly correct in C, you should explicitly cast this pointer. In OOP such casting is called upcasting and is always safe.) Therefore, all functions designed for the QEvent structure are automatically available to the ScoreEvt structure as well as other structures derived from QEvent. Figure 1.10(C) shows the UML class diagram depicting the inheritance relationship between ScoreEvt and QEvent structures.

QP uses single inheritance quite extensively not just for derivation of events with parameters, but also for derivation of state machines and active objects. Of course, the C++ version of QP uses the native C++ support for class inheritance rather than "derivation of structures." You'll see more examples of inheritance later in this chapter and throughout the book.

Because events are explicitly shared among most of the application components, it is convenient to declare them in the separate header file game.h shown in Listing 1.2. The explanation section immediately following the listing illuminates the interesting points.

# Listing 1.2 Signals, event structures, and active object interfaces defined in file game.h

```
```cpp
enum GameSignals {
    TIME_TICK_SIG = Q_USER_SIG,    /* signals used in the game * /
    PLAYER_TRIGGER_SIG,    /* published by Player (ISR) to trigger the Missile * /
    PLAYER_QUIT_SIG,       * / published by Player (ISR) to quit the game * /
    GAME_OVER_SIG,         * / published by Ship when it finishes exploding * /
    * / insert other published signals here ... * /
    MAX_PUB_SIG,         * / the last published signal * /
    PLAYER_SHIP_MOVE_SIG,  /* posted by Player (ISR) to the Ship to move it * /
    BLINK_TIMEOUT_SIG,     * / signal for Tunnel's blink timeout event * /
    SCREEN_TIMEOUT_SIG,    * / signal for Tunnel's screen timeout event * /
    TAKE_OFF_SIG,          * / from Tunnel to Ship to grant permission to take off * /
    HIT_WALL_SIG,          * / from Tunnel to Ship when Ship hits the wall * /
    HIT_MINE_SIG,          * / from Mine to Ship or Missile when it hits the mine * /
    SHIP_IMG_SIG,          * / from Ship to the Tunnel to draw and check for hits * /
    MISSILE_IMG_SIG,       * / from Missile to the Tunnel to draw and check for hits * /
    MINE_IMG_SIG,          * / sent by Mine to the Tunnel to draw the mine * /
}
```
```