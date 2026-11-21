L1.15(1) Not much has been added except the creation of the message queue that is used by Task1(), Task2(), Task3(), and Task4().

L1.15(2) As with Example #2, TaskStartCreateTasks() create six tasks. The difference is that each task is assigned an entry in the TaskUserData[] array. As each task is created, it's assigned a name just as I did when I created TaskStart() [see L1.14(I)].

As soon as TaskStart() calls OSTimeDly(OS_TICKS_PER_SEC), uC/OS-II locates the next highest priority task that's ready to run, which is Task1(). Listing 1.16 shows the code for Task1(), Task2(), Task3(), and Task4() because I discuss them next.

# Listing 1.16 Example #3, TEST.C, Task1() through Task4().

```
void Task1(void *pdata)
{
    char *msg;
    INT8U err;

    pdata = pdata;
    for (;;) {
        msg = (char *)OSQPend(MsgQueue, 0, &err);      (1)
        PC_DispStr(70, 13, msg, DISP_FGND_YELLOW + DISP_BGND_BLUE); (2)
        OSTimeDlyHMSM(0, 0, 0, 100);                    (3)
    }
}

void Task2(void *pdata)
{
    char msg[20];

    pdata = pdata;
    strcpy(&msg[0], "Task 2");
    for (;;) {
        OSQPost(MsgQueue, (void *)&msg[0]);             (4)
        OSTimeDlyHMSM(0, 0, 0, 500);                    (5)
    }
}
```