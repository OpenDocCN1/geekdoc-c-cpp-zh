Listing 16-1 shows the function prototype of `OSPendMulti()` and Figure 16-2 exhibits an array of `OS_PEND_DATA` elements.

```
OS_OBJ_QTY  OSPendMulti (OS_PEND_DATA  *p_pend_data_tbl,
                             OS_OBJ_QTY    tbl_size,
                             OS_TICK       timeout,
                             OS_OPT        opt,
                                             *p_err);
```

# Listing 16-1 OSPendMulti() prototype

| | PrevPtr | NextPtr | TCBPtr | PendObjPtr | RdyObjPtr | RdyMsgPtr | RdyMsgSize | RdyTS |
|---|---|---|---|---|---|---|---|---|
| [0] | PrevPtr | NextPtr | TCBPtr | PendObjPtr | RdyObjPtr | RdyMsgPtr | RdyMsgSize | RdyTS |
| [1] | PrevPtr | NextPtr | TCBPtr | PendObjPtr | RdyObjPtr | RdyMsgPtr | RdyMsgSize | RdyTS |
| [2] | PrevPtr | NextPtr | TCBPtr | PendObjPtr | RdyObjPtr | RdyMsgPtr | RdyMsgSize | RdyTS |
| ... | | | | | | | | |
| [N-1] | PrevPtr | NextPtr | TCBPtr | PendObjPtr | RdyObjPtr | RdyMsgPtr | RdyMsgSize | RdyTS |

# Figure 16-2 Array of OS_PEND_DATA

L16-1(1) `OSPendMulti()` is passed an array of `OS_PEND_DATA` elements. The caller must instantiate an array of `OS_PEND_DATA`. The size of the array depends on the total number of kernel objects that the task wants to pend on. For example, if the task wants to pend on three semaphores and two message queues then the array contains five `OS_PEND_DATA` elements as shown below:

```
OS_PEND_DATA  my_pend_multi_tbl[5];
```