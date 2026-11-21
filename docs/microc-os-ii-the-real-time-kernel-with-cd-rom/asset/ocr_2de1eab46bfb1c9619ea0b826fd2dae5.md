# 15.04.07 OSTaskStatHook()

OS_CPU_C.C doesn't do anything in this function. See Example 3 in Chapter 1 for an example on what you can do with OSTaskStatHook().

# Listing 15.9 OS_CPU_C.C, OSTaskStatHook().

```
void OSTaskStatHook (void)
{
}
```

# 15.04.08 OSTimeTickHook()

OS_CPU_C.C doesn't do anything in this function.

# Listing 15.10 OS_CPU_C.C, OSTimeTickHook().

```
void OSTimeTickHook (void)
{
}
```

# 15.04.09 OSInitHookBegin()

OS_CPU_C.C doesn't do anything in this function.

# Listing 15.11 OS_CPU_C.C, OSInitHookBegin().

```
void OSInitHookBegin (void)
{
}
```

# 15.04.10 OSInitHookEnd()

OSInitHookEnd() is called just before OSInit() returns, which means that OSInit() initialized µC/OS-II's memory-partition services (which to use this port you should have set OS_MEM_EN to 1 in OS_CFG.H). OSInitHook() simply calls OSFPInit() (see Section 15.04.02, “OSFPInit()”) which is responsible for setting up the memory partition reserved to hold the contents of floating-point registers for each task. The code for OSInitHookEnd() is shown in Listing 15.12.

# Listing 15.12 OS_CPU_C.C, OSInitHookEnd().

```
void OSInitHookEnd (void)
{
    OSFPInit();
}
```