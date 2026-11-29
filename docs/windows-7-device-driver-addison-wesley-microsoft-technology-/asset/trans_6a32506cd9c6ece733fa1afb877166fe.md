

要防止设备中断，驱动程序调用 NICDisableInterrupt，然后使用驱动程序定义的 NIC_ACK_INTERRUPT 宏在硬件中确认中断。最后，它通过调用 WdfInterruptQueueDpcForIsr 排队一个 DPC，然后返回。

## 12.2.2 中断的延迟处理

当 DPC 运行时，KMDF 调用驱动程序的 EvtInterruptDpc 回调。该函数执行设备特定的中断处理，并为设备重新启用中断。它在 DISPATCH_LEVEL 级别运行，因此不得尝试任何可能导致页错误（或等待任何调度程序对象）的操作。

### 12.2.2.1 EvtInterruptDpc 回调的代码

以下是 PCIDRV 示例的 EvtInterruptDpc 回调：

```c
VOID
NICEVTINTERRUPTDPC(
    IN      WDFINTERRUPT      WdfInterrupt,
    IN      WDFOBJECT         WdfDevice
    )
{
    PFDO_DATA   fdoData = NULL;

    fdoData = FdoGetData (WdfDevice);

    WdfSpinLockAcquire (fdoData->RcvLock);
    NICHandleRcvInterrupt (fdoData);
    WdfSpinLockRelease (fdoData->RcvLock);

    // Handle send interrupt.
    WdfSpinLockAcquire (fdoData->SendLock);
    NICHandleSendInterrupt (fdoData);
    WdfSpinLockRelease (fdoData->SendLock);

    // Check if any queued sends need to be reprocessed.
    NICCheckForQueuedSends (fdoData);
    // Start the receive unit if it was stopped
    WdfSpinLockAcquire (fdoData->RcvLock);
    NICStartRecv (fdoData);
    WdfSpinLockRelease (fdoData->RcvLock);
    // Reenable the interrupt.
    WdfInterruptSynchronize (
        WdfInterrupt,
        NICEnableInterrupt,
        fdoData);
    return;
}
```

此回调中的大部分代码都是设备特定的。但是，其使用自旋锁值得注意。

当驱动程序创建其 I/O 队列时，它还创建了两个自旋锁，并将其句柄存储在设备上下文区域中。一个（RcvLock）保护与读取相关的缓冲区和操作，SendLock 保护与写入相关的缓冲区和操作。在此函数中，它使用这些自旋锁在处理 I/O 操作结果时防止抢占和并发用户。驱动程序调用 WdfSpinLockAcquire 和 WdfSpinLockRelease 来获取和释放锁。

当驱动程序完成所有设备特定处理后，它会重新启用中断。重新启用中断的函数（NICEnableInterrupt）必须在 DIRQL 级别运行，因此驱动程序调用 WdfInterruptSynchronize 来运行它。WdfInterruptSynchronize 接收中断对象的句柄、要运行的函数的指针（NICEnableInterrupt）以及设备上下文区域的指针，它将该指针作为参数传递给 NICEnableInterrupt。WdfInterruptSynchronize 将 IRQL 提升到 DIRQL 并调用 NICEnableInterrupt。当 NICEnableInterrupt 完成时，KMDF 将 IRQL 降低到 DISPATCH_LEVEL 并返回。

## 12.3 映射资源

KMDF 驱动程序在其 EvtDevicePrepareHardware 回调中为其硬件映射资源，并在其 EvtDeviceReleaseHardware 回调中取消映射这些资源。这些回调为驱动程序提供了一种方法，以便在设备进入操作（D0）状态之前立即准备其设备硬件，并在设备离开该状态后进行处理。这两个例程始终成对调用——也就是说，KMDF 调用 EvtDevicePrepareHardware 后，它始终会在再次调用 EvtDevicePrepareHardware 之前调用 EvtDeviceReleaseHardware。

每当为设备分配资源时，KMDF 在调用 EvtDeviceD0Entry 之前会调用驱动程序的 EvtDevicePrepareHardware 回调——具体来说，是在初始设备枚举期间以及资源重新平衡后的上电期间。EvtDevicePrepareHardware 应该映射设备资源，但不应加载固件或执行其他设备初始化任务。USB 设备的驱动程序也可能在此回调中获取设备和配置描述符并选择配置。驱动程序不应尝试在此回调中访问其设备硬件。

EvtDeviceReleaseHardware 撤销 EvtDevicePrepareHardware 所做的任何工作。例如，如果 EvtDevicePrepareHardware 映射资源，EvtDeviceReleaseHardware 会释放它们。

在其 EvtDevicePrepareHardware 函数中，驱动程序调用 WdfCmResourceListGetCount 来获取系统分配给其设备的资源数量，然后调用 WdfCmResourceListGetDescriptor 来获取列表中特定资源的详细信息。

单台机器上的芯片组可以将硬件资源映射到 I/O 空间或内存空间，无论设备本身如何设计。为了实现平台独立性，所有驱动程序都应支持这两种映射类型，就像 PCIDRV 示例所做的那样。对于 I/O 和内存映射资源，KMDF 驱动程序采取的步骤与 WDM 驱动程序采取的步骤类似：

- 对于 I/O 映射资源（CmResourceTypePort），驱动程序保存资源映射的基址和范围，并保存指向它将用于访问该资源的 HAL PORT 函数的指针。
- 对于内存映射资源（CmResourceTypeMemory），驱动程序检查分配的大小是否足够。如果是，它通过调用 MmMapIoSpace 将返回的物理地址映射到虚拟地址，并保存指向它将用于访问该资源的 HAL REGISTER 函数的指针。

对于中断资源，KMDF 驱动程序只需在 EvtDriverDeviceAdd 处理过程中创建一个中断对象，如前面的讨论中所述。该对象本身会获取其资源，无需驱动程序干预。

### 12.3.1 映射资源的代码

示例驱动程序支持的 PCI 设备有三个基地址寄存器（BAR）：BAR 0 是内存映射的，BAR 1 是 I/O 映射的，BAR 3 是闪存映射的。驱动程序确定是使用 I/O 映射的 BAR 还是内存映射的 BAR 来访问控制和状态寄存器。

示例驱动程序会检查内存和 I/O 空间中的寄存器。在某些平台上，I/O 寄存器可以映射到内存空间；每个驱动程序都应编写代码来处理这种情况。

在 PCIDRV 示例中，映射资源的代码被隔离在 NICMapHwResources 函数中，该函数由 PciDrvEvtDevicePrepareHardware 调用。NICMapHwResources 有两个参数：指向设备上下文区域的指针（FdoData）和传递给 PciDrvEvtDevicePrepareHardware 的已翻译资源列表句柄（ResourcesTranslated）。驱动程序必须使用已翻译的资源将设备寄存器映射到端口和内存空间。

以下示例代码摘录自 pcidrv\sys\Hw\Nic_init.c 文件。它展示了 PCIDRV 示例如何映射硬件资源。

```c
NTSTATUS
NICMapHwResources (
    IN OUT PFDO_DATA FdoData,
    WDFCMRESLIST ResourcesTranslated
    )
{
    PCM_PARTIAL_RESOURCE_DESCRIPTOR   descriptor;
    ULONG                               i;
    NTSTATUS                            status = STATUS_SUCCESS;
    BOOLEAN                             bResPort = FALSE;
    BOOLEAN bResInterrupt = FALSE;
    BOOLEAN bResMemory = FALSE;
    ULONG numberOfBARs = 0;
    PAGED_CODE ();

    for (i = 0; i < WdfCmResourceListGetCount(ResourcesTranslated); i++)
    {
        descriptor =
        WdfCmResourceListGetDescriptor
        (ResourcesTranslated, i);
        if (!descriptor)
        {
            return STATUS_DEVICE_CONFIGURATION_ERROR;
        }
        switch (descriptor->Type)
        {
        case CmResourceTypePort:// We will increment the BAR count only for valid
            // resources. Do not count the private device types
            // added by the PCI bus driver.
            //

            numberOfBARs++;

            //
            // The resources are listed in the same order as the
            // BARs in the configuration space, so this should
            // be the second one.
            //

            if (numberOfBARs != 2)
            {
                status = STATUS_DEVICE_CONFIGURATION_ERROR;
                return status;
            }// The port is in I/O space on this machine.
            // We should use READ_PORT_Xxx
            // and WRITE_PORT_Xxx functions to read or
            // write to the port.//

            FdoData->IoBaseAddress =
            ULongToPtr (descriptor->u.Port.Start.LowPart);
            FdoData->IoRange = descriptor->u.Port.Length;

            //
            // Since all our accesses are USHORT wide, we will
            // create an accessor table just for these two
            // functions.
            //
            FdoData->ReadPort = NICReadPortUShort;
            FdoData->WritePort = NICWritePortUShort;

            bResPort = TRUE;
            FdoData->MappedPorts = FALSE;
            break;

        case CmResourceTypeMemory:
            numberOfBARs++;
            if (numberOfBARs == 1)
            {
                //
                // Our CSR memory space should be 0x1000 in
                // size.
                //
                ASSERT (descriptor->u.Memory.Length == 0x1000);
                FdoData->MemPhysAddress =
                descriptor->u.Memory.Start;
                FdoData->CSRAddress = MmMapIoSpace (
                descriptor->u.Memory.Start,
                NIC_MAP_IOSPACE_LENGTH,
                MmNonCached);
                bResMemory = TRUE;
            }

            else if (numberOfBARs == 2)
            {
                //
                // The port is in memory space on this machine.
                // Call MmMapIoSpace to map the
                // physical to virtual address, and use the
                // READ/WRITE_REGISTER_XXX function
                // to read or write to the port.
                //
                FdoData->IoBaseAddress = MmMapIoSpace (
                descriptor->u.Memory.Start,
                descriptor->u.Memory.Length,
                MmNonCached);
            }
        }
    }
}
```

