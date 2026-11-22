```
/*
****************************************************************************************
*
*                               INCLUDES
****************************************************************************************
*/

#include "C8051F020.h"       /* special function registers definitions for the C8051F020 */
#include "PaulOS_F020.h"     /* RTOS system calls definitions */
```

```
/*
****************************************************************************************
*
*                               STRUCTURE DEFINITIONS
****************************************************************************************
*/

struct task_param
{
    uchar stackptr;
    uchar flags;
    uchar intnum;
    uint  timeout;
    uint  interval_count;
    uint  interval_reload;
    char  stack[STACKSIZE];
};

struct task_param xdata task[NOOPTASKS + 1];
```

```
/*
****************************************************************************************
*
*                               GLOBAL VARIABLES
****************************************************************************************
*/

bit   bdata IntFlag;        // Flag indicating a task waiting for an interrupt was found
bit   bdata TmrQFlag;       // Flag indicating that a task timed out
bit   bdata Priority;       // Flag indicating whether priority is enabled or disabled
```