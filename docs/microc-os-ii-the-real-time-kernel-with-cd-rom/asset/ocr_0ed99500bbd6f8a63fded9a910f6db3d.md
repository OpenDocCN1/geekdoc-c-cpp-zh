# Notes/Warnings

+   1. Mailboxes must be created before they are used.
+   2. You should not call OSMboxPend() from an ISR.

# Example

```
OS_EVENT *CommMbox;

void CommTask(void *pdata)
{
    INT8U err;
    void *msg;

    pdata = pdata;
    for (;;) {
        .
        .
        .
        msg = OSMboxPend(CommMbox, 10, &err);
        if (err == OS_NO_ERR) {
            .
            .   /* Code for received message */
            .
        } else {
            .
            .   /* Code for message not received within timeout */
            .
        }
        .
        .
    }
}
```