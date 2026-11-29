# A-11 Fixed-Size Memory Partitions – Memory Management

![](bbox=[0.155, 0.21, 0.845, 0.365])

```
void
OSMemCreate (OS_MEM *p_mem,
     CPU_CHAR *p_name,
     void *p_addr,
     OS_MEM_QTY n_blks,
     OS_MEM_SIZE blk_size,
     OS_ERR *p_err);
```

```
void *
OSMemGet (OS_MEM *p_mem,
          OS_ERR *p_err);
```

```
void
OSMemPut (OS_MEM *p_mem,
          void *p_blk,
          OS_ERR *p_err);
```