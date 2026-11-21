The display functions provided in PC.C perform direct writes to video RAM even though BIOS services in most PCs can do the same thing but in a portable fashion. I chose to write directly to video memory for performance reasons.

PC.C contains the following five functions, which are further described in the interface section of this chapter.

| Function | Description |
| :--- | :--- |
| PC_DispChar() | To display a single ASCII character anywhere on the screen |
| PC_DispClrCol() | To clear a single column |
| PC_DispClrRow() | To clear a single row (or line) |
| PC_DispClrScr() | To clear the screen |
| PC_DispStr() | To display an ASCII string anywhere on the screen |

# 18.01 Saving and Restoring DOS's Context

The current DOS environment is saved by calling PC_DOSSaveReturn() (see Listing 18.1) and is called by main() to:

+   1. Set up µC/OS-II's context switch vector,
+   2. Set up the tick ISR vector,
+   3. Save DOS's context so that we can return to DOS when we need to terminate execution of a µC/OS-II based application.

A lot happens in PC_DOSSaveReturn() so you might need to look at the code in Listing 18.1 to follow along.

# Listing 18.1 Saving the DOS environment.

```
void PC_DOSSaveReturn (void)
{
    PC_ExitFlag = FALSE;       (1)
    OSTickDOSCtr = 1;          (2)
    PC_TickISR = PC_VectGet(VECT_TICK); (3)

    OS_ENTER_CRITICAL();
    PC_VectSet(VECT_DOS_CHAIN, PC_TickISR); (4)
    OS_EXIT_CRITICAL();

    setjmp(PC_JumpBuf);        (5)
}
```