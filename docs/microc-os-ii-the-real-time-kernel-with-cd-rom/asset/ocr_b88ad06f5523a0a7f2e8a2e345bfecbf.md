# Listing 9.9 Unlinking an OS_FLAG_NODE. (Continued)

```
if (pnode_next != (OS_FLAG_NODE *)0) {
    pnode_next->OSFlagNodePrev = (OS_FLAG_NODE *)0;
}
} else {
    pnode_prev->OSFlagNodeNext = pnode_next;
    if (pnode_next != (OS_FLAG_NODE *)0) {
        pnode_next->OSFlagNodePrev = pnode_prev;
    }
}
#if OS_TASK_DEL_EN > 0
ptcb = (OS_TCB *)pnode->OSFlagNodeTCB;
ptcb->OSTCBFlagNode = (void *)0;
#endif
}
```

# Figure 9.5 Removing an OS_FLAG_NODE from the wait list.

![](bbox=[0.08, 0.43, 0.88, 0.91])