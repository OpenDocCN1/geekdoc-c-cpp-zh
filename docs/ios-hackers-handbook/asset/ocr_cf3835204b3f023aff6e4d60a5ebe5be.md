implementation of TCMalloc used on the iPhone is the same one used on Mac OS X, you can perform all the debugging needed on Mac OS X using DTrace. This section doesn't cover the details of Dtrace or the D language, but presents two scripts that ease the debugging process. These scripts will be extremely useful for your exploitation work.

The first script records allocations of all sizes and prints a stack trace:

```
```
#pragma D option mangled

BEGIN
{
    printf("let's start with js tracing");
}

pid$target:JavaScriptCore:__ZN3WTF10fastMallocEm:entry
{
    printf("Size %d\n", arg0);
    ustack(4);
}
```
```

The second one allows you to trace allocations and deallocations of a specific size:

```
```
#pragma D option mangled

BEGIN
{
    printf("let's start with allocation tracing");
}

pid$target:JavaScriptCore:__ZN3WTF10fastMallocEm:entry
{
    self->size = arg0;
}

pid$target:JavaScriptCore:__ZN3WTF10fastMallocEm:return
/self->size == 60/
{
    printf("Pointer 0x%x\n", arg1);
    addresses[arg0] = 1;
    ustack(2);
}

pid$target:JavaScriptCore:__ZN3WTF8fastFreeEPv:entry
/addresses[arg0] /
```
```