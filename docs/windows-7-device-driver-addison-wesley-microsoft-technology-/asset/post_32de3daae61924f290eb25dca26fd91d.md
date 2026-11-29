
KMDF automatically provides for the correct behavior in device parent/child relationships. If both a parent and a child device are powered down and the child must power up, KMDF automatically returns the parent to full power and then powers up the child.

To manage idle devices, the KMDF state machine notifies the driver to remove the device from the working state and put it in the designated low-power state when the device is idle and to return the device to the working state when there are requests to process.

To accomplish these power transitions, a driver includes a set of callback routines. These routines are called in a defined order, and each conforms to a “contract” so that both the device and the system are guaranteed to be in a particular state when the driver is called to perform an action. This support makes it much easier for drivers to power down idle devices. The driver simply sets an appropriate time-out value and low-power state for its device and notifies KMDF of these values; KMDF calls the driver to power down the device at the correct times.

In addition, requests received by the framework and not yet delivered to the device driver can affect the power state of the device. If the driver has not configured a queue for power management, the framework can automatically restore device power before it delivers the request to the driver. It can also automatically stop and start the queue in response to Plug and Play and power events.

Finally, the driver that manages power policy for the device can specify whether a user can control both the behavior of the device while it is idle and the capability of the device to wake up the system. All the driver must do is specify the appropriate enumerator value when it initializes certain power policy settings. KMDF enables the necessary property sheet through Windows Management Instrumentation (WMI), and Device Manager displays it.

## 7.2 Device Enumeration and Startup

To prepare the device for operation, KMDF calls the driver's callback routines in a fixed sequence. The sequence varies somewhat depending on the driver's role in the device stack.

### 7.2.1 Startup Sequence for a Function or Filter Device Object

The following example shows the callbacks for an FDO or filter DO that is involved in bringing a device to the fully operational state, starting from the Device Inserted state at the bottom of the figure.

| Description | Callback |
|---|---|
| **Device Operational** | |
| Enable self-managed I/O, if driver supports it | EvtDeviceSelfManagedIoInit or EvtDeviceSelfManagedIoRestart |
| Start power-managed queues (called only if EvtIoStop was previously called during power-down) | EvtIoResume |
| Disarm wake signal, if it was armed | EvtDeviceDisarmWakeFromSx EvtDeviceDisarmWakeFromS0 (called only during power-up; not called during resource rebalance) |
| Enable DMA, if driver supports it | EvtDmaEnablerSelfManagedIoStart EvtDmaEnablerEnable EvtDmaEnablerFill |
| Connect interrupts | EvtDeviceD0EntryPostInterruptsEnabled EvtInterruptEnable |
| Notify driver of state change | EvtDeviceD0Entry |
| **Restart from here if device is in low-power state** | |
| Prepare hardware for power | EvtDevicePrepareHardware |
| Change resource requirements | EvtDeviceRemoveAddedResources EvtDeviceFilterAddResourceRequirements EvtDeviceFilterRemoveResourceRequirements |
| **Restart from here if rebalancing resources** | |
| Create device object | EvtDriverDeviceAdd |
| **Device Inserted** | |

The spaces between the entries in the preceding example mark the steps that are involved in starting a device. The column on the left side of the figure describes the step, and the column on the right lists the event callbacks that accomplish it.

At the bottom of the figure, the device is not present on the system. When the user inserts it, KMDF begins by calling the driver's **EvtDriverDeviceAdd** callback so that the driver can create a device object to represent the device. KMDF continues calling the driver's callback routines by progressing up through the sequence until the device is operational. Remember that KMDF invokes the event callbacks in bottom-up order as shown in the figure, so **EvtDeviceFilterRemoveResourceRequirements** is called before **EvtDeviceFilterAddResourceRequirements**, and so forth.

If the device was stopped to rebalance resources or was physically present but not in the working state, not all of the steps are required as the figure shows.

### 7.2.2 Startup Sequence for a Physical Device Object

The following shows the callbacks for a bus driver (PDO) that are involved in bringing a device to the fully operational state, starting Device Inserted state at the bottom of the figure.

| Description | Callback |
|---|---|
| **Device Operational** | |
| Enable wake signal, if a wake request from the previous power-down is still pending | EvtDeviceEnableWakeAtBus |
| Enable self-managed I/O, if driver supports it | EvtDeviceSelfManagedIoInit or EvtDeviceSelfManagedIoRestart |
| Start power-managed queues | EvtIoResume (called only if EvtIoStop was called during power-down) |
| Enable DMA, if driver supports it | EvtDmaEnablerSelfManagedIoStart EvtDmaEnablerEnable EvtDmaEnablerFill |
| Connect interrupts | EvtDeviceD0EntryPostInterruptsEnabled EvtInterruptEnable |
| Notify driver of state change | EvtDeviceD0Entry |
| Disable wake signal, if it was | EvtDeviceDisableWakeAtBus (called only during power-up; not called during resource rebalance) |
| **Restart from here if device is in low-power state** | |
| Prepare hardware for power | EvtDevicePrepareHardware |
| **Restart from here if rebalancing resources or if device remained physically present after logical removal** | |
| Create device object | EvtDriverDeviceAdd |
| Report resource requirements | EvtDeviceResourceRequirementsQuery EvtDeviceResourcesQuery |
| Enumerate child devices | EvtChildListCreateDevice |
| **Device Inserted** | |

KMDF does not physically delete a PDO until the corresponding device is physically removed from the system. For example, if a user disables the device in Device Manager but does not physically remove it, KMDF retains its device object. Thus, the three steps at the bottom of the preceding example occur only during Plug and Play enumeration—that is, during initial boot or when the user plugs in a new device.

If the device was previously disabled but not physically removed, KMDF starts by calling the EvtDevicePrepareHardware callback.

## 7.2.3 Device Power-Down and Removal

KMDF can remove a device from the operational state for several reasons:

- To put the device in a low-power state because it is idle or the system is entering a sleep state.
- To rebalance resources.
- To remove the device after the user has requested an orderly removal.
- To disable the device in response to the user's request in Device Manager.

As in enumeration and power-up, the sequence of callbacks depends on the driver's role in device management.

### 7.2.3.1 Power-Down and Removal Sequence for a Function or Filter Driver Object

The following shows the sequence of callbacks that are involved in power-down and removal for an FDO or filter DO. The sequence starts at the top of the figure with an operational device that is in the working power state (D0).

| Description | Function |
|---|---|
| Suspend self-managed I/O, if driver supports it | EvtDeviceSelfManagedIoSuspend |
| Stop power-managed queues | EvtIoStop |
| Arm wake signal, if driver supports it | EvtDeviceArmWakeFromSx EvtDeviceArmWakeFromS0 (called only during transitions to low power, not during resource rebalance or device removal) |
| Disable DMA, if driver supports it | EvtDmaEnablerSelfManagedIoStop EvtDmaEnablerDisable EvtDmaEnablerFlush |
| Disconnect interrupts | EvtDeviceD0ExitPreInterruptsDisabled EvtInterruptDisable |
| Notify driver of state change | EvtDeviceD0Exit |
| **Stop here if transitioning to low-power state** | |
| Release hardware | EvtDeviceReleaseHardware |
| **Stop here if rebalancing resources** | |
| Purge power-managed queues | EvtIoStop |
| Flush I/O buffers, if driver supports self-managed I/O | EvtDeviceSelfManagedIoFlush |
| Purge non-power-managed queues | EvtIoStop |
| Clean up I/O buffers, if driver supports self-managed I/O | EvtDeviceSelfManagedIoCleanup |
| Delete device object's context area | EvtCleanupContext EvtDestroyContext |
| **Device Removed** | |
