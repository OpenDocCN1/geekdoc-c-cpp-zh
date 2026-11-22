```
case DOWN_SIG: {
    me->code <<= 1;
    return Q_HANDLED();
}
case ARM_SIG: {
    if ((me->code == me->defuse) {
        return Q_TRAN(&bomb4_setting);
    }
    return Q_HANDLED();
}
case TICK_SIG: {
    if (((TickEvt const *)e)->fine_time == 0) {
        --me->timeout;
        BSP_display(me->timeout);
        if (me->timeout == 0) {
            BSP_boom(); /* destroy the bomb */
        }
    }
    return Q_HANDLED();
}
return Q_IGNORED();
}
```

+   (1) Every application C file that uses the QP framework must include the qp_port.h header file. This header file contains the specific adaptation of QP to the given processor, operating system, and compiler, which is called a port--in this case, the "qp_port.h" header file, located in the directory <qp>/qpc/ports \80x86\dos\tcpp101\\.

+   (2) The application also includes the board support package.

+   (3) All signals used in the application are enumerated.

+   (4) The user signals must be offset by Q_USER_SIG, to avoid overlapping the reserved signals.

+   (5) The TickEvt structure represents TICK events with the fine_time parameter described in the explanation to Figure 3.2(8).

+   (6) The TickEvt structure derives from QEvent structure, as described in the sidebar "Single Inheritance in C" in Chapter 1. By convention, I name the base structure member super.

+   (7) The event parameter(s) are added after the member super.