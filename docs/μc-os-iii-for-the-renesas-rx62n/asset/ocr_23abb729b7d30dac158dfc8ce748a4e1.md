# EXAMPLE

```
void main (void)
{
    OS_ERR  err;

    OSInit(&err);                   /* Initialize uC/OS-III    */
    /* Check "err"                 */
    :

    OSStart(&err);                  /* Start Multitasking        */
    /* Check "err"                 */
    /* Code not supposed to end up here! */
}
```