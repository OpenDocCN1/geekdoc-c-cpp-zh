```
return (int)pBuff;
}
```

# LISTING 5-3: test.c

```
#include <stdlib.h>
void test(int num);
extern int *pBuff;
void test(int num)
{
    pBuff[0] = num;
}
```

# LISTING 5-4: Makefile

```
## TODO: EDIT next set of lines according to OS
## WINDOWS OS specific vars.
CC=icl
DEL=del
OBJ=.obj

# LINUX SPECIFIC, uncomment these for LINUX
# CC=icc
# DEL=rm -Rf
# OBJ=.o

# ================== DO NOT EDIT BELOW THIS LINE ==================
CPFLAGS =
LFLAGS =

OBJS = main.$(OBJ) test.$(OBJ)
TARGET = main

.C.$(OBJ) :
	$(CC) -c $(CPFLAGS) $<

$(TARGET).exe:$(OBJS) Makefile
	$(LD) $(LFLAGS) $(OBJS) $(LIBS) -o $@

clean:
	$(DEL) $(OBJS)
	$(DEL) $(TARGET).exe
```