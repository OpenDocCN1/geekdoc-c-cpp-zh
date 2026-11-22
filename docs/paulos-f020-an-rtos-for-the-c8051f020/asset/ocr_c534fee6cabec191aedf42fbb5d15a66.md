```
}
}
}
/* The first task in the READY queue */
Running = ReadyQ[0];        /* becomes the new running task */
/* The new running task's stack */
/* area is copied to internal RAM */
temp = task[Running].stackptr;
internal = MAINSTACK;
/* The new running task's USED stack area is copied to internal RAM */
i=0;
do {
    *(internal++) = task[Running].stack[i++];
} while (internal<temp);
SP = task[Running].stackptr; /* The new running task's SP is restored */
/* such that the new task will execute. */
EA = 1;
}
```

# DENMARK IS HIRING

Are you looking to further your cleantech career in an innovative environment with excellent work/life balance? Think Denmark! Visit cleantech.talentattractiondenmark.com

![](bbox=[0.12, 0.6, 0.93, 0.73])

> > "In Denmark you can find great engineering jobs and develop yourself professionally. Especially in the wind sector you can learn from the best people in the industry and advance your career in a stable job market."

Mireia Marré, Advanced Engineer from Spain. Working in the wind industry in Denmark since 2010.

Empower your career - think Denmark