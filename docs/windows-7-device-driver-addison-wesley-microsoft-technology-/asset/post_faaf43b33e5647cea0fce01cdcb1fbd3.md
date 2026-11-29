
### 12.1.3 Enabling and Disabling Interrupts

A KMDF driver's EvtInterruptEnable callback enables interrupts for its device. KMDF calls this function during the device transition to D0, after EvtDeviceD0Entry has returned. The callback is called at DIRQL for the device with the interrupt spin lock held; therefore, the callback should quickly enable the interrupt and return. If the driver requires additional processing after enabling its interrupt, it should set an EvtDeviceD0EntryPostInterruptsEnabled callback, which KMDF calls at PASSIVE_LEVEL.

EvtInterruptEnable is called with two parameters: a handle to the interrupt object and a handle to the device object that is associated with the interrupt object. The driver passes the device object handle to the accessor function for its device context area, where it has stored information about its device registers. With the returned pointer, the driver can access the hardware registers as required to enable the interrupt.

A KMDF driver's EvtInterruptDisable callback disables interrupts for its device. KMDF calls this function during a device transition out of the D0 state, but before it calls EvtDeviceD0Exit. Like EvtInterruptEnable, EvtInterruptDisable is called at DIRQL for the device and with the interrupt spin lock held; therefore, it should quickly disable the interrupt and return. If the driver requires additional processing before disabling its interrupt, it should set an EvtDeviceD0EntryPreInterruptsDisabled callback, which KMDF calls at PASSIVE_LEVEL.

The EvtInterruptDisable callback is passed the same two parameters as the EvtInterruptEnable callback and proceeds to undo the actions that were performed in that callback.

### 12.1.4 Code to Enable Interrupts

In the PCIDRV sample, the EvtInterruptEnable callback appears in isrdpc.c. The required code is quite simple, as the following shows:

```
NTSTATUS
NICEvtInterruptEnable(
    IN WDFINTERRUPT Interrupt,
    IN WDFOBJECT AssociateDevice
    )
{
    PFDO_DATA fdoData;
    fdoData = FdoGetData(AssociateDevice);
    NICEEnableInterrupt(Interrupt, fdoData);
    return STATUS_SUCCESS;
}
```

NICEEnableInterrupt is simply a macro that sets the PCI device register to enable interrupts.

### 12.1.5 Code to Disable Interrupts

In the PCIDRV sample, the EvtInterruptDisable callback (also in isrdpc.c) simply calls the internal NICDisableInterrupt macro to set the PCI device register to disable interrupts. The following is the code:

```
NTSTATUS
NICEvtInterruptDisable(
    IN WDFINTERRUPT Interrupt,
    IN WDFDEVICE AssociatedDevice
    )
{
    PFDO_DATA fdoData;
    fdoData = FdoGetData(AssociatedDevice);
    NICDisableInterrupt(fdoData);
    return STATUS_SUCCESS;
}
```

### 12.1.6 Post-Interrupt Enable and Pre-Interrupt Disable Processing

Some devices cause interrupt storms if they are initialized after their interrupts are enabled. The driver for such a device must therefore be able to perform initialization after the device enters D0 but before its interrupt is enabled. Other devices, however, cannot be initialized until the interrupt is enabled. To enable correct operation of both types of devices, KMDF supplies post-interrupt enable and pre-interrupt disable events for which drivers can register.

When powering up a device, KMDF invokes a driver's callbacks in the following order:

- EvtDeviceD0Entry
- EvtInterruptEnable
- EvtDeviceD0EntryPostInterruptsEnabled

KMDF calls EvtDeviceD0Entry first. Drivers that must initialize their devices before the interrupt is connected (for example, to prevent interrupt storms) should do so in this callback. Next, KMDF calls EvtInterruptEnable. Drivers should enable their interrupts and do little or nothing else in this function because it is called at DIRQL. Finally, KMDF calls EvtDeviceD0EntryPostInterruptsEnabled at PASSIVE_LEVEL. Drivers that must initialize their devices after the interrupt is connected should do so in this callback.

At power-down, KMDF calls the corresponding paired functions in the opposite order:

- EvtDeviceD0ExitPreInterruptsDisabled
- EvtInterruptDisable
- EvtDeviceD0Exit

To undo work done by the EvtDeviceD0EntryPostInterruptsEnabled, a driver registers an EvtDeviceD0ExitPreInterruptsDisabled function. Like the post-enable function, the pre-disable function does work at PASSIVE_LEVEL in preparation for disabling the interrupt.

A driver must register the post-interrupt enable and pre-interrupt disable callbacks in the WDF_PNPOWER_EVENT_CALLBACKS structure before creating the device object. The PCIDRV sample fills this structure in its EvtDriverDeviceAdd callback, as follows:

```
pnpPowerCallbacks.EvtDeviceD0EntryPostInterruptsEnabled =
NICEvtDeviceD0EntryPostInterruptsEnabled;
pnpPowerCallbacks.EvtDeviceD0ExitPreInterruptsDisabled =
NICEvtDeviceD0ExitPreInterruptsDisabled;
```

In the current version of the PCIDRV sample, both of these functions are stubs.

## 12.2 Handling Interrupts

When a device interrupts, Windows calls the driver to service the interrupt. However, more than one device can be connected to a single interrupt vector. Internally, the operating system keeps a list of the InterruptService routines of the drivers for devices that interrupt at the same level. When an interrupt signal arrives, Windows traverses the list and calls the drivers in sequence until one of them acknowledges and services the interrupt.

KMDF intercepts the call from the operating system and, in turn, calls the **EvtInterruptIsr** callback that the driver registered. Like traditional **InterruptService** functions, this callback runs at **DIRQL**. Because **EvtInterruptIsr** runs at such a high IRQL, it should do its work quickly and then return. Remember that it cannot take any action that would cause a page fault (or wait on any dispatcher objects) because it runs at an IRQL greater than **APC_LEVEL**.

The **EvtInterruptIsr** callback should perform the following tasks, and nothing more:

- Determine whether its device is interrupting, and if not, return **FALSE** immediately.
- Stop the device from interrupting.
- Queue a DPC to perform any work related to the interrupt.

The **EvtInterruptIsr** function is called with a handle to the interrupt object for the driver’s device and a **ULONG** value that specifies the message ID if the device is configured for MSIs and zero otherwise.

### 12.2.1 Code for EvtInterruptIsr Callback

The following is the **PCIDRV** sample’s **EvtInterruptIsr** callback (which is defined in **pcidrv\\sys\\hw\\isrdpc.c**):

```
BOOLEAN
NICEVT_INTERRUPT_ISR(
    IN  WDFINTERRUPT  Interrupt,
    IN  ULONG         MessageID
)
{
    BOOLEAN         InterruptRecognized = FALSE;
    PFDO_DATA       FdoData = NULL;
    USHORT          IntStatus;

    UNREFERENCED_PARAMETER (MessageID);

    FdoData = FdoGetData (WdfInterruptGetDevice (Interrupt));

    // Process the interrupt if it is enabled
    // and active.
    if (!NIC_INTERRUPT_DISABLED (FdoData) &&
        NIC_INTERRUPT_ACTIVE (FdoData))
    {
        InterruptRecognized = TRUE;

        // Disable the interrupt. It will be reenabled in
        // NICEvtInterruptDpc.
        //

        NICDisableInterrupt (FdoData);

        //
        // Acknowledge the interrupt (s) and get status
        //
        NIC_ACK_INTERRUPT (FdoData, IntStatus);
        WdfInterruptQueueDpcForIsr (Interrupt);
    }
    return InterruptRecognized;
}
```

The **PCIDRV** sample's first step is to determine whether its device is interrupting. To do so, it must check its device registers. It gets a handle to the device object that is associated with the interrupt object by calling the **WdfInterruptGetDevice** method and then passes that handle to **FdoGetData** to get a pointer to the device context area. In the context area, the driver stored a pointer to its mapped hardware registers.

The **NIC_INTERRUPT_DISABLED** and **NIC_INTERRUPT_ACTIVE** macros (defined in **pcidrv.sys\\Hw_Nic_def.h**) check the hardware registers to determine whether interrupts have been disabled for the device and whether they are currently active. If interrupts have been disabled, the device cannot possibly have generated the interrupt. The same is true if the device's interrupt is enabled but not currently active. In either case, the driver returns with **InterruptRecognized** set to **FALSE**. (For most drivers, checking whether device interrupts have been recognized is unnecessary.)

However, if interrupts have not been disabled and an interrupt is currently active, the device must have generated the interrupts. In this case, the driver sets **InterruptRecognized** to **TRUE**.
