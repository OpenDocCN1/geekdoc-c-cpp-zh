# NOTES/WARNINGS

Mutexes must be created before they are used.

# EXAMPLE

```
OS_MUTEX DispMutex;

void main (void)
{
  OS_ERR err;

  :
  OSInit(&err);       /* Initialize uC/OS-III    */
  :
  OSMutexCreate(&DispMutex,
               "Display Mutex",
               &err); /* Create Display Mutex    */

  /* Check "err"    */
  :
  OSStart(&err);      /* Start Multitasking      */
}
```