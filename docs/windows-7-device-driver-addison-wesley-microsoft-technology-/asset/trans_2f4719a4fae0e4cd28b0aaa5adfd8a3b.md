

```c
PdoData->ReadPort = NICReadRegisterUShort;
PdoData->WritePort = NICWriteRegisterUShort;
PdoData->MappedPorts = TRUE;
bResPort = TRUE;
}
else if (numberOfBARs == 3)
{
    // Our flash memory should be 1MB in size. We
    // don't access it, so do not bother mapping it.
    // ASSERT (descriptor->u.Memory.Length ==
    //     0x1000000);
}
else
{
    status =
        STATUS_DEVICE_CONFIGURATION_ERROR;
    return status;
}
break;
case CmResourceTypeInterrupt:
    ASSERT (bResInterrupt);
    bResInterrupt = TRUE;
    break;
default:
    // This could be a device-private type added by
    // the PCI bus driver. We shouldn't filter this
    // or change the information contained in it.
    break;
}
// Make sure we got all the resources to work with.
//
if (! (bResPort && bResInterrupt && bResMemory))
{
    status =
        STATUS_DEVICE_CONFIGURATION_ERROR;
}
return status;
}
```

驱动程序在一个从零开始并持续到列表中最后一个资源的循环中解析已翻译资源的列表。驱动程序通过调用 WdfCmResourceListGetCount 函数来确定列表中的资源数量。

对于列表中的每个资源，驱动程序调用 WdfCmResourceListGetDescriptor 以获取指向资源描述符的指针。资源描述符是一个枚举值，用于指示资源的类型。（如果您熟悉 WDM 驱动程序，会注意到资源类型与 WDM 的资源类型相同。）

对于 CmResourceTypePort 资源，驱动程序将起始地址和范围保存在设备上下文区域中，然后设置用于访问端口资源的函数地址。

对于 CmResourceTypeMemory 资源，驱动程序同样将起始地址和范围保存在设备上下文区域中，但随后使用 MmMapIoSpace 映射资源并获取可通过该地址访问它们的虚拟地址。

对于 CmResourceTypeInterrupt 资源，驱动程序无需保存资源信息，因为当驱动程序创建 WDFINTERRUPT 对象时，KMDF 会为驱动程序透明地处理此事。示例驱动程序仅出于完整性检查此资源。

### 12.3.2 取消映射资源的代码

当设备被移除或系统重新平衡资源时，驱动程序必须在 EvtDeviceReleaseHardware 回调中释放其映射的资源。KMDF 在调用驱动程序的 EvtDeviceD0Exit 函数后调用此函数。

PCIDRV 示例在内部函数 NICUnmapHwResources 中执行此操作，该函数在其 EvtDeviceReleaseHardware 中被调用。NICUnmapHwResources 出现在 pcidrv/sys/hw/nic_init.c 源文件中，并按以下方式释放资源：

```c
if (FdoData->CSRAddress)
{
    MmUnmapIoSpace (FdoData->CSRAddress,
                    NIC_MAP_IO_SPACE_LENGTH);
    FdoData->CSRAddress = NULL;
}
if (FdoData->MappedPorts)
{
    MmUnmapIoSpace (FdoData->IoBaseAddress,
                    FdoData->IoRange);
    FdoData->IoBaseAddress = NULL;
}
```

本页故意留空

## 编程多个 I/O 队列和编程 I/O

本章介绍了设备驱动程序开发中涉及 I/O 队列处理的重要方面。

### 13.1 编程 I/O 队列简介

驱动程序在创建和配置 I/O 队列时有多种选择。最重要的是确定要排队的 I/O 请求、使用哪种分发类型，以及是否让 KMDF 管理队列。一个设备对象可以拥有任意数量的 I/O 队列，并且每个队列可以配置得不同。

每个设备对象的一个队列可以配置为默认队列，KMDF 将驱动程序未专门配置到其他队列的请求放入该队列。如果设备对象有一个默认队列和一个或多个其他队列，KMDF 会将特定请求排队到相应配置的队列中，并将所有其他请求排队到默认队列中。如果设备对象没有默认队列，KMDF 仅将特定请求类型排队到配置的队列中，并且对于功能驱动程序或总线驱动程序，会失败所有其他请求。（对于筛选器驱动程序，它会将所有其他请求传递给下一个较低级别的驱动程序。）

队列的分发类型决定了 KMDF 何时将队列中的 I/O 请求提交给驱动程序。KMDF 支持三种分发类型：

- 顺序
- 并行
- 手动

KMDF 一次将顺序队列中的一个请求提交给驱动程序。当第一个请求到达时，KMDF 调用为请求类型和队列指定的事件回调。驱动程序完成请求后，如果队列不为空，KMDF 会为另一个请求调用事件回调。因此，顺序队列用于同步 I/O。默认情况下，队列配置为顺序（WdfIoQueueDispatchSequential）。

对于并行队列，KMDF 在请求到达时立即将其提交给驱动程序。KMDF 在发送另一个请求之前不会等待任何“正在进行”的请求完成。正在进行的请求是当前处于活动状态的 I/O 请求——即，它不在队列中且尚未完成。因此，并行队列可用于异步 I/O。

对于手动队列，KMDF 不将请求提交给驱动程序。相反，驱动程序在准备好处理请求时必须调用 WdfIoQueueRetrieveRequest。因此，驱动程序可以使用手动排队来处理同步或异步 I/O。

驱动程序可以通过调用 WdfIoQueueStop 或 WdfIoQueueStopSynchronously 来暂时停止从顺序或并行队列传递请求，具体取决于队列类型和暂停传递的原因。要重新启动队列，驱动程序调用 WdfIoQueueStart。

默认情况下，KMDF 处理已排队 I/O 请求的 I/O 取消操作。因此，如果用户在 KMDF 将 I/O 请求排队但尚未将其提交给驱动程序时取消该请求，KMDF 会将其从队列中移除并以 STATUS_CANCELED 完成它。驱动程序可以通过为队列注册 EvtIoCanceledOnQueue 回调来请求通知；否则，KMDF 会在不通知驱动程序的情况下取消请求。

请求被分发给驱动程序后，除非驱动程序专门将其标记为可取消并注册 EvtRequestCancel 回调，否则无法取消。如果驱动程序将请求转发到另一个队列，它会立即再次变为可取消。

同样，默认情况下，KMDF 处理 I/O 队列的电源管理，每个 I/O 队列都继承其关联设备的电源状态。在即插即用或电源状态转换期间，以及设备不在工作状态的任何时候，KMDF 会排队传入的 I/O 请求但不将其分发给驱动程序。因此，如果驱动程序在设备进入 D0 之前创建其队列，则队列处于 WDF_IO_QUEUE_STOPPED 状态，KMDF 会排队任何针对该设备的 I/O 请求。当设备进入工作状态时，KMDF 恢复提交请求。驱动程序在配置每个队列时可以通过将配置结构的 PowerManaged 字段设置为 FALSE 来更改此默认值。

驱动程序还可以指定队列是否接受具有零长度缓冲区的 I/O 请求。默认情况下，KMDF 不会将此类请求分发给驱动程序；相反，它会以 STATUS_SUCCESS 完成它们。

### 13.2 创建和配置队列

要创建和配置队列，驱动程序执行以下步骤：

- 1. 定义 WDF_IO_QUEUE_CONFIG 结构以保存队列的配置设置。
- 2. 通过调用 WDF_IO_QUEUE_CONFIG_INIT 或 WDF_IO_QUEUE_CONFIG_INIT_DEFAULT_QUEUE 函数（用于默认队列）初始化配置结构。这些函数接受指向配置结构的指针和一个定义队列分发类型的枚举值。
- 3. 如果队列使用顺序或并行分发，则在 WDF_IO_QUEUE_CONFIG 结构中为此队列设置事件回调。驱动程序可以为以下一个或多个 I/O 事件设置回调：EvtIoRead、EvtIoWrite、EvtIoDeviceControl、EvtIoInternalDeviceControl、EvtIoStop、EvtIoResume 和 EvtIoCanceledOnQueue。
- 4. 如果默认值不合适，则在队列配置结构中为 PowerManaged 和 AllowZeroLengthRequests 字段设置布尔值。
- 5. 通过调用 WdfIoQueueCreate 创建队列，传递指向 WDFDEVICE 对象的句柄、指向填充好的 WDF_IO_QUEUE_CONFIG 结构的指针、指向 WDF_OBJECT_ATTRIBUTES 结构的指针，以及用于接收创建的队列实例句柄的指针。
- 6. 通过调用 WdfDeviceConfigureRequestDispatching 指定 KMDF 应该将哪些 I/O 请求定向到队列。

