In addition to being able to display a visual representation of the IOKit class hierarchy, the inheritance relationship between classes is very useful when reversing the functionality of an IOKit class. With this information it is possible to check the methods inside the method table of a class and determine if the same method is also used in the parent class. If the method is not found in the parent's method table, it has been overwritten in the child class. But in case it is found, it was just inherited from the parent. This allows you to distinguish specific functionality added by a child class.

When reversing IOKit drivers it comes in handy that, although the drivers themselves are closed source and come without symbols, the IOKit base classes are part of the main kernel and come with symbols and source code. And because these are C++ class methods, their symbols are in mangled form and reveal the method prototype even without access to the source code. This also means that walking up the inheritance tree, from a given method, allows you to determine if the overwritten method was one of the methods of an IOKit base class. In this case, the original symbol can be used to create a new symbol for the derived class, as shown in the following example from the method table of the IOFlashControllerUserClient class:

```
80558488 DCD __ZN9IOService16gallowPowerChangeEm+1
8055848C DCD __ZN10IOService1cancelPowerChangeEm+1
80558490 DCD __ZN9IOService15powerChangeDoneEm+1
805584F4 DCD sub_805552B24+1
805584F8
DCD __ZN12IOUserClient24registerNotificationPortEP8ipc_portm+1
805584FC
DCD __ZN21IOUserClient12initWithTaskEP4taskPvmP120SDictionary+1
DCD
```

You can then compare this to the method table of the parent class IOUserClient, which reveals the original symbol of the overwritten method:

```
80270120 DCD __ZN9IOService16gallowPowerChangeEm+1
80270124 DCD __ZN10IOService1cancelPowerChangeEm+1
80270128 DCD __ZN9IOService15powerChangeDoneEm+1
8027012C DCD
__ZN12IOUserClient14externalMethodEjP20IOExternalMethodArguments
P24IOExternalMethodDispatchP8OSObjectPv+1
80270130 DCD
__ZN12IOUserClient24registerNotificationPortEP8ipc_portm+1
80270134 DCD
__ZN12IOUserClient12initWithTaskEP4taskPvmP120SDictionary+1
```

The overwritten method is called externalMethod, and after demangling the symbol further you get its full prototype:

```
externalMethod(unsigned int, IOExternalMethodArguments *,
IOExternalMethodDispatch *, OSObject *, void *)
```