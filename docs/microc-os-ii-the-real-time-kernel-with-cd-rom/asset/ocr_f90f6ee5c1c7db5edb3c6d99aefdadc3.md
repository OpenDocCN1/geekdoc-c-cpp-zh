messages. Two elements are needed to create a message queue: an OS_EVENT structure and an array of pointers. The depth of the queue is determined by the number of pointers allocated in the pointer array. In this case, the message queue contains 20 entries.

main() is shown in Listing 1.14. Once more, only the new features are described.

# Listing 1.14 Example #3, TEST.C main().

```
void main (void)
{
    PC_DispClrScr(DISP_BGND_BLACK);

    OSInit();

    PC_DOSSaveReturn();

    PC_VectSet(uCOS, OSCtxSw);

    PC_ElapsedInit();

    strcpy(TaskUserData[TASK_START_ID].TaskName, "StartTask");             (1)
    OSTaskCreateExt(TaskStart,
                    (void *)0,
                    &TaskStartStk[TASK_STK_SIZE - 1],
                    TASK_START_PRIO,
                    TASK_START_ID,
                    &TaskStartStk[0],
                    TASK_STK_SIZE,
                    &TaskUserData[TASK_START_ID],
                    0);                                                    (2)

    OSStart();
}
```

L1.14(1) Before a task is created, we assign a name to the task using the ANSI C library function strcpy(). The name is stored in the data structure [see L1.13(1)] assigned to the task.

L1.14(2) TaskStart() is created using OSTaskCreateExt() and passed a pointer to its user data structure. The TCB of each task in μC/OS-II can store a pointer to a user-provided data structure (see Chapter 3, “Kernel Structure” for details). This feature allows you to extend the functionality of μC/OS-II, as you will see shortly.