```
else {
/* notify the request sender that the request was ignored.. . */
printf("Request #d IGNORED.\n",
(int)((RequestEvt const * )e)->ref_num);
}
return Q_HANDLED();
. case TERMINATE_SIG: {
return Q_TRAN(&TServer_final);
}
return Q_SUPER(&QHsm_top);
}
```

```
/*..........................................................................*/
QState TServer_receiving(TServer * me, QEvent const * e) {
switch (e->sig) {
case Q_ENTRY_SIG: {
printf("receiving-->ENTRY.\n");
QTimeEvt_fireIn(&me->receivedEvt, (QActive *)me,
/* one-shot timeout in 1 second */
BSP_TICKS_PER_SEC);
return Q_HANDLED();
}
case Q_EXIT_SIG: {
QTimeEvt_disarm(&me->receivedEvt);
return Q_HANDLED();
}
case RECEIVED_SIG: {
return Q_TRAN(&TServer_authorizing);
}
return Q_SUPER(&TServer_busy);
}
```

```
/*..........................................................................*/
QState TServer_authorizing(TServer * me, QEvent const * e) {
switch (e->sig) {
case Q_ENTRY_SIG: {
printf("authorizing-->ENTRY.\n");
QTimeEvt_fireIn(&me->authorizedEvt, (QActive *)me,
/* one-shot timeout in 2 seconds */
2 * BSP_TICKS_PER_SEC);
return Q_HANDLED();
}
case Q_EXIT_SIG: {
QTimeEvt_disarm(&me->authorizedEvt);
return Q_HANDLED();
}
case AUTHORIZED_SIG: {
return Q_TRAN(&TServer_idle);
}
```