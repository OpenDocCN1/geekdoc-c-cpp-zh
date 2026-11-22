# 8.4.1 The qep_port.h Header File

Listing 8.17 shows the qep_port.h header file for Linux. The GNU gcc compiler supports the C99 standard, so I simply include the <stdint.h> file. I have also increased the event signal size to 2 bytes, which gives you 64K different signals. With this configuration, the size of QEvent base structure is just 3 bytes, which most 32-bit compilers will pad to 4 bytes.

```
Listing 8.17 The qep_port.h header file for Linux

#ifndef qep_port_h
#define qep_port_h

#define Q_SIGNAL_SIZE 2          /* 2-byte (64K) signal space */

#include <stdint.h>              /* C99-standard exact-width integers */
#include "qep.h"                 /* QEP platform-independent public interface */

#endif                           /* qep_port.h */
```

# 8.4.2 The qf_port.h Header File

Listing 8.18 shows the qf_port.h header file for Linux. You typically should not need to change this file as you move to a different POSIX-compliant OS.

```
Listing 8.18 The qf_port.h header file for Linux; boldface indicates
elements of the Pthread API

#ifndef qf_port_h
#define qf_port_h

/* Linux event queue and thread types */
(1) #define QF_EQUEUE_TYPE        QSQueue
(2) #define QS_OBJ_SBJECT_TYPE    pthread_cond_t
(3) #define QF_THREAD_TYPE    pthread_t

/* The maximum number of active objects in the application */
(4) #define QF_MAX_ACTIVE    63

/* various QF object sizes configuration for this port */
(5) #define QF_EQUEUE_SIZ    4
(6) #define QF_EQUEUE_CTR_SIZE 4
(7) #define QF_MPOOL_SIZ    4
(8) #define QF_MPOOL_CTR_SIZE 4
(9) #define QF_TIMEEVT_CTR_SIZE 4
```