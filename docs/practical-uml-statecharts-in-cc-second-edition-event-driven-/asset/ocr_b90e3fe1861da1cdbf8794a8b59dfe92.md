```
Listing 9.6 main() function for the DPP application with the µC/OS-II RTOS on DOS (file \qp>\qp\examples\80x86\ucos2\tcpp101\l \dpp\main.c)
#include "qp_port.h"
#include "dpp.h"
#include "bsp.h"
/* --------------------------------------------------------------- */
/* Local-scope objects ------------------------------------------- */
(1) static OS_STK i_philoStk[N_PHILO] [256]; /* stacks for the Philosophers */
(2) static OS_STK i_tableStk[256]; /* stack for the Table */
(3) static OS_STK i_ucosTaskStk[256]; /* stack for the ucosTask */
/* --------------------------------------------------------------- */
int main(int argc, char *argv[]) {
    ...
    for (n = 0; n < N_PHILO; ++n) {
(4)     QActive_start(AO_Philo[n],
        i_philoQueueSto[n], Q_DIM(i_philoQueueSto[n]),
        i_philoStk[n], sizeof(i_philoStk[n]), QEvent *)0);
    }
(5)     QActive_start(AO_Table, (uint8_t) (N_PHILO + 1),
        i_tableQueueSto, Q_DIM(i_tableQueueSto),
        i_tableStk, sizeof(i_tableStk), QEvent *)0);
    /* create a uC/OS-II task to start interrupts and poll the keyboard */
(6)     OSTaskCreate(ucosTask,
        (void *)0,
        &i_ucosTaskStk[Q_DIM(i_ucosTaskStk) - 1], /* pdata */
        0); /* the highest uC/OS-II priority */
    QF_run(); /* run the QF application */
    return 0;
}
```

(1-3) You need to statically allocate the private stacks for all µC/OS-II tasks that you use in the application. Here, I have oversized all stacks of to 256 of 16-bit stack entries (see definition of OS_STK in the µC/OS-II port file os_cpu.h). However, µC/OS-II allows each stack to have a different size.

(4-5) The stack storage is passed to the active objects through the stkSto and stkSize parameters of the QActive_start() function.

(6) I also create additional "raw" µC/OS-II task ucosTask() that starts all interrupts and polls the keyboard to find out when to terminate the application. The body of the ucosTask() function is shown in Listing 9.7.