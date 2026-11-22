NOTE

The Tables 12.1 and 12.2 show only the memory used directly by the QP-nano components but do not include the memory required by the application. In particular, you don't see the stack usage or the RAM required by active objects and their event queues.

# Table 12.1: QP-nano memory usage in bytes for various settings of the configuration parameters (MSP430/IAR compiler/optimization-High/Size)

| Configuration Number | Q_NFSM | Q_NHSM | Q_PARAM_SIZE | Q_TIMEEVT_CTR_SIZE | QF_MAX_ACTIVE | QK_PREEMPTIVE | qepn.c (RAM/ROM) | qfn.c (RAM/ROM) | qkn.c (RAM/ROM) | QP-nano Total (RAM/ROM) |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | | 0 | 0 | 4 | | | 0/110 | 6/420 | N/A | 6/530 |
| 2 | | ✓ | 2 | 0 | 4 | | 0/110 | 6/474 | N/A | 6/584 |
| 3 | | ✓ | 0 | 0 | 8 | | 0/110 | 6/504 | N/A | 6/614 |
| 4 | | ✓ | 2 | 2 | 8 | | 0/110 | 9/578 | N/A | 9/688 |
| 5 | ✓ | | 2 | 2 | 8 | | 0/634 | 9/578 | N/A | 9/1,212 |
| 6 | | 2 | 2 | 8 | | | 0/722 | 9/578 | N/A | 9/1,300 |
| 7 | | ✓ | 0 | 0 | 4 | ✓ | 0/110 | 3/207 | 4/246 | 7/563 |
| 8 | | ✓ | 2 | 0 | 4 | ✓ | 0/110 | 3/238 | 4/268 | 7/616 |
| 9 | | ✓ | 0 | 0 | 8 | ✓ | 0/110 | 3/207 | 4/292 | 7/609 |
| 10 | | ✓ | 2 | 2 | 8 | ✓ | 0/110 | 6/313 | 4/314 | 10/737 |
| 11 | ✓ | | 2 | 2 | 8 | ✓ | 0/634 | 6/313 | 4/314 | 10/1,261 |
| 12 | | 2 | 2 | 8 | | ✓ | 0/722 | 6/313 | 4/314 | 10/1,349 |