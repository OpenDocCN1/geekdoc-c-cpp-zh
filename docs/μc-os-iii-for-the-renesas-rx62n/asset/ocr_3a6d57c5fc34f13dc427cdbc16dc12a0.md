![](bbox=[0.25, 0.18, 0.75, 0.55])

Figure 13-3 Using a counting semaphore

```
BUF *BufReq (void)
{
    BUF *ptr;

    Wait on semaphore;
    ptr = OSMemGet(...);    /* Get a buffer */
    return (ptr);
}

void BufRel (BUF *ptr)
{
    OSMemPut(..., (void *)ptr, ...);    /* Return the buffer */
    Signal semaphore;
}
```

Listing 13-9 Buffer management using a semaphore.