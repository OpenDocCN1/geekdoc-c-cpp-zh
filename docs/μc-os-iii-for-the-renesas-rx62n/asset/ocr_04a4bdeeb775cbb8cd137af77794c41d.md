| Function Name | Operation |
| :--- | :--- |
| OSSemCreate() | Create a semaphore. |
| OSSemDel() | Delete a semaphore. |
| OSSemPend() | Wait on a semaphore. |
| OSSemPendAbort() | Abort the wait on a semaphore. |
| OSSemPost() | Signal a semaphore. |
| OSSemSet() | Force the semaphore count to a desired value. |

When used for synchronization, a semaphore keeps track of how many times it was signaled using a counter. The counter can take values between 0 and 255, 65,535, or 4,294,967,295, depending on whether the semaphore mechanism is implemented using 8, 16, or 32 bits, respectively. For µC/OS-III, the maximum value of a semaphore is determined by the data type OS_SEM_CTR (see OS_TYPE.H), which is changeable, as needed (assuming access to µC/OS-III’s source code). Along with the semaphore’s value, µC/OS-III keeps track of tasks waiting for the semaphore to be signaled.