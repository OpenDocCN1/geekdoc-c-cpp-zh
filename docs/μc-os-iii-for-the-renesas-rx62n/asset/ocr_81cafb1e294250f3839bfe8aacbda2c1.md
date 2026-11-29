| Code | Description |
| :--- | :--- |
| OS_ERR_NONE | if the call was successful. |
| OS_ERR_PTR_INVALID | if either p_free or p_used are NULL pointers. |
| OS_ERR_TASK_NOT_EXIST | if the stack pointer of the task is a NULL pointer. |
| OS_ERR_TASK_OPT | if OS_OPT_TASK_STK_CHK is not specified when creating the task being checked. |
| OS_ERR_TASK_STK_CHK_ISR | if calling this function from an ISR. |

# RETURNED VALUE

None

# NOTES/WARNINGS

+   Execution time of this task depends on the size of the task's stack.

+   The application can determine the total task stack space (in number of bytes) by adding the value of *p_free and *p_used.

+   The #define CPU_CFG_STK_GROWTH must be declared (typically from OS_CPU.H). When this #define is set to CPU_STK_GROWTH_IO_TO_HI, the stack grows from low memory to high memory. When this #define is set to CPU_STK_GROWTH_HI_TO_IO, the stack grows from high memory to low memory.