# Listing 1.10 Example #2, TEST.C, Task2() and Task3(). (Continued)

```
void Task3 (void *data)
{
    char dummy[500];
    INT16U i;

    data = data;
    for (i = 0; i < 499; i++) {
        dummy[i] = '?';
    }

    for (;;) {
        PC_DispChar(70, 16, '|', DISP_FGND_WHITE + DISP_BGND_BLUE);
        OSTimeDly(20);
        PC_DispChar(70, 16, '\\', DISP_FGND_WHITE + DISP_BGND_BLUE);
        OSTimeDly(20);
        PC_DispChar(70, 16, '-', DISP_FGND_WHITE + DISP_BGND_BLUE);
        OSTimeDly(20);
        PC_DispChar(70, 16, '/', DISP_FGND_WHITE + DISP_BGND_BLUE);
        OSTimeDly(20);
    }
}
```

# Listing 1.11 Example #2, TEST.C, Task4() and Task5().

```
void Task4 (void *data)
{
    char txmsg;
    INT8U err;

    data = data;
    txmsg = 'A';
    for (;;) {
        OSMboxPost(TxMbox, (void *)&txmsg);    (1)
        OSMboxPend(AckMbox, 0, &err);          (2)
        txmsg++;                               (3)
        if (txmsg == 'Z') {
            txmsg = 'A';
        }
    }
}
```