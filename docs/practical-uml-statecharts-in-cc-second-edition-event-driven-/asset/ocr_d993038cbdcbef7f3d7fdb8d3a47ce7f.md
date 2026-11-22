```
```c
Philos_ctor();                 /* instantiate all Philosopher active objects */
Table_ctor();                  /* instantiate the Table active object */

(2)  BSP_init(argc, argv);     /* initialize the BSP (including QS) */
     QF_init();                /* initialize the framework and the underlying RT kernel */

(3)  QS_FILTER_ON(QS_ALL_RECORDS);       /* setup the QS filters ... */
(4)  QS_FILTER_OFF(QS_QF_INT_LOCK);
(5)  QS_FILTER_OFF(QS_QF_INT_UNLOCK);
(6)  QS_FILTER_OFF(QS_QF_SCHEDULE);
                               /* provide object dictionaries... */
(7)  QS_OBJ_DICTIONARY(1_amplPoolSto);
(8)  QS_OBJ_DICTIONARY(l_tableQueueSto);
(9)  QS_OBJ_DICTIONARY(l_philoQueueSto[0]);
     QS_OBJ_DICTIONARY(l_philoQueueSto[1]);
     QS_OBJ_DICTIONARY(l_philoQueueSto[2]);
     QS_OBJ_DICTIONARY(l_philoQueueSto[3]);
     QS_OBJ_DICTIONARY(l_philoQueueSto[4]);

     QF_psInit(l_subscrSto, Q_DIM(l_subscrSto)); /* init publish-subscribe */
                               /* initialize event pools ... */
     QF_poolInit(l_smlPoolSto, sizeof(l_smlPoolSto), sizeof(l_smlPoolSto[0]));

     for (n = 0; n < N_PHILO; ++n) {   /* start the active objects... */
         QActive_start(AO_Philo[n], (uint8_t)(n + 1),
                       l_philoQueueSto[n], Q_DIM(l_philoQueueSto[n]),
                       (void *)0, 0, (QEvent *)0);
     }
     QActive_start(AO_Table, (uint8_t)N_PHILO + 1,
                   l_tableQueueSto, Q_DIM(l_tableQueueSto),
                   (void *)0, 0, (QEvent *)0);

     QF_run();                 /* run the QF application */
     return 0;
}
```
```

+   (1) When the QS tracing is enabled (i.e., the macro Q_SPY is defined), the header file qp_port.h includes the QS active interface qs.h (see Listing 11.3).

+   (2) The BSP initialization also initializes QS (see Listing 11.17).

+   (3) Right after initialization, all QS global filters are disabled. Here I enable all global filters.

+   (4-6) I disable the high-volume trace records to avoid overrunning the QS trace buffer (see Section 11.3.7).