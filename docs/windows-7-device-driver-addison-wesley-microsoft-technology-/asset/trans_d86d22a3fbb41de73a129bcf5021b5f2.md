

```c
WdfObjectDereference (tagRequest);

if (status == STATUS_NOT_FOUND)
{
    // The TagRequest disappeared
    // for some reason - either it was
    // canceled or dispatched to the driver.
    // Other requests might match our
    // criteria so restart the search.
    prevTagRequest = tagRequest = NULL;
    continue;
}

if (!NT_SUCCESS (status))
{
    status = STATUS_UNSUCCESSFUL;
    break;
}

// Found a request. Drop the extra reference
// before returning.
ASSERT (*Request == tagRequest);
status = STATUS_SUCCESS;
break;
}
else
{
    // This is not the request we need. Drop the
    // reference on the tagRequest after looking for
    // the next request.
    prevTagRequest = tagRequest;
    continue;
}
} while (TRUE);

return status;
}
```

示例驱动程序首先调用 **WDF_REQUEST_PARAMETERS_INIT** 来初始化 **WDF_REQUEST_PARAMETERS** 结构。稍后，当驱动程序调用 **WdfIoQueueFindRequest** 时，KMDF 会在此结构中返回请求的参数。

接下来，驱动程序初始化用于跟踪已保存请求的变量。变量 **prevTagRequest** 持有驱动程序检查过的上一个请求的句柄，而 **tagRequest** 持有当前请求的句柄。驱动程序在开始搜索前将两个值都初始化为 **NULL**。

搜索在循环中进行。每次 **NICGetIoctlRequest** 调用 **WdfIoQueueFindRequest** 时，它会传递 **prevTagRequest** 以指示 KMDF 从何处开始搜索，并传递指向 **tagRequest** 的指针以接收当前请求的句柄。**WdfIoQueueFindRequest** 还接受队列句柄、相关文件对象句柄以及指向已初始化 **WDF_REQUEST_PARAMETERS** 结构的指针。**PCIDRV** 示例不使用文件对象，因此为对象句柄传递 **NULL**。请注意，驱动程序在每次调用前都会重新初始化 **WDF_REQUEST_PARAMETERS** 结构，从而确保不会接收到旧数据。

在循环的第一次迭代中，**prevTagRequest** 为 **NULL**。因此，搜索从队列的开头开始。**WdfIoQueueFindRequest** 搜索队列并返回请求的参数（在 **Params** 变量中）和请求的句柄（在 **tagRequest** 中）。为防止另一个组件在驱动程序检查请求时将其删除，**WdfIoQueueFindRequest** 会对请求增加一个引用。

**NICGetIoctlRequest** 将请求参数结构中返回的函数代码值与调用者传入的函数代码进行比较。如果代码匹配，驱动程序会调用 **WdfIoQueueRetrieveFoundRequest** 来出队请求。**WdfIoQueueRetrieveFoundRequest** 接受三个参数：队列句柄、**WdfIoQueueFindRequest** 返回的指示要出队哪个请求的句柄，以及指向将接收出队请求句柄位置的指针。

当 **WdfIoQueueRetrieveFoundRequest** 成功返回时，驱动程序“拥有”检索到的请求。它通过调用 **WdfObjectDereference** 删除先前对请求采用的额外引用。然后它退出循环，**NICGetIoctlRequest** 函数返回指向检索到的请求的句柄。调用者随后可以执行满足请求者所需的 I/O 操作。

如果函数代码不匹配，驱动程序将 **prevTagRequest** 设置为 **tagRequest**，以便搜索从队列中的当前位置开始。但是，驱动程序尚未取消引用 **prevTagRequest** 所表示的请求对象。它必须保持此引用，直到 **WdfIoQueueFindRequest** 在循环的下一次迭代中返回。然后循环再次执行。这次，如果 **WdfIoQueueFindRequest** 成功找到请求，驱动程序会删除 **WdfIoQueueFindRequest** 为 **prevTagRequest** 获取的引用，然后像上一次迭代一样比较函数代码。

如果请求不再在队列中，**WdfIoQueueFindRequest** 将返回 STATUS_NOT_FOUND。例如，如果请求已被取消或已被另一个线程检索，则它可能不在队列中。如果在 **tagRequest** 中传递的句柄无效，**WdfIoQueueRetrieveFoundRequest** 也可能返回相同的状态。如果发生其中任何一种错误，驱动程序将从开头重新开始搜索。如果这些方法因任何其他原因（例如队列耗尽）失败，驱动程序将退出循环。

## 13.6 读取和写入注册表

KMDF 包含众多方法，驱动程序可使用这些方法读取和写入注册表。这些方法使驱动程序能够创建、打开和关闭注册表项，并查询、更改和删除项及其中各个数据项的值。

要读取注册表项的值，驱动程序打开注册表项，然后调用查询注册表数据的方法。驱动程序可以在创建设备对象之前或之后读取注册表。

要在创建设备对象之前读取注册表，驱动程序使用以下参数调用 **WdfFdoInitOpenRegistryKey** 方法：

- 传递给其 **EvtDriverDeviceAdd** 函数的 **WDFDEVICE_INIT** 结构的句柄。
- 标识要打开的项的 **ULONG** 值。
- 指示所需访问类型的位掩码。
- 可选的属性结构。
- 用于接收 **WDFKEY** 对象句柄的位置。

**WDFDEVICE_INIT** 结构包含框架在创建设备对象之前所需的设置。**WdfFdoInitOpenRegistryKey** 需要其中一些信息，以便能够找到请求的项。

要在创建设备对象之后读取注册表，驱动程序使用设备对象句柄（而不是 **WDFDEVICE_INIT** 结构）调用 **WdfDeviceOpenRegistryKey**。

要获取项中单个设置的值，驱动程序必须查询该项。KMDF 提供多种查询方法，每种方法返回不同类型的值。例如，如果信息以 ULONG 形式存储，驱动程序会使用项句柄、指向值名称的指针以及指向用于接收值的 ULONG 变量的指针调用 **WdfRegistryQueryULong**。完成查询后，驱动程序通过调用 **WdfRegistryClose** 关闭注册表项。

### 13.6.1 读取和写入注册表的代码

PCIDRV 示例提供以下功能：

- 读取由其他用户模式或内核模式组件写入的 REG_DWORD 注册表值。
- 读取存储在设备项下的 REG_DWORD 注册表值。
- 写入存储在设备项下的 REG_DWORD 注册表值。

这些函数位于 **pcidrv.c** 源文件中。

PCIDRV 示例驱动程序的 **PciDrvReadFdoRegistryKeyValue** 函数在 **EvtDriverDeviceAdd** 回调中调用，在驱动程序创建设备对象之前调用。它读取驱动程序的 INF 在安装时写入的项，该项指示驱动程序是否作为 **NDIS** 上边缘微型端口驱动程序安装。此信息很重要，因为它决定了驱动程序是否注册某些电源策略和 I/O 事件回调。如果驱动程序作为上边缘微型端口驱动程序安装，则它不是其设备的电源策略管理器；**NDIS** 管理电源策略。

以下是此函数的源代码：

```c
BOOLEAN
PciDrvReadFdoRegistryKeyValue (
    __in PWDFDEVICE_INIT DeviceInit,
    __in PWCHAR Name,
    __out PULONG Value
    )
{
    WDFKEY hKey = NULL;
    NTSTATUS    status;
    BOOLEAN     retValue = FALSE;
    UNICODE_STRING valueName;

    PAGED_CODE();

    *Value = 0;
    status = WdfFdoInitOpenRegistryKey (DeviceInit,
                                         PLUGPLAY_REGKEY_DEVICE,
                                         STANDARD_RIGHTS_ALL,
                                         WDF_NO_OBJECT_ATTRIBUTES,
                                         &hKey
                                         );

    if (NT_SUCCESS (status))
    {
        RtlInitUnicodeString (&valueName, Name);
        status = WdfRegistryQueryULong (hKey,
                                         &valueName,
                                         Value
                                         );

        if (NT_SUCCESS (status))
        {
            retValue = TRUE;
        }

        WdfRegistryClose (hKey);
    }

    return retValue;
}
```

首先，驱动程序初始化将接收请求的项值的 **Value** 参数。接下来，它通过调用 **WdfFdoInitOpenRegistryKey** 打开注册表项。**WDFDEVICE_INIT** 对象提供识别驱动程序特定项所需的信息。下一个参数是包含标识要打开的项的标志的 **ULONG**；常量 **PLUGPLAY_REGKEY_DEVICE** 指示设备的硬件项。尽管示例请求对注册表的所有访问权限（**STANDARD_RIGHTS_ALL**），但驱动程序仅读取项而不写入，因此 **STANDARD_RIGHTS_READ** 也可行。最后，驱动程序指定 **WDF_NO_OBJECT_ATTRIBUTES** 以指示它未为项对象传递属性结构。输出参数 **hKey** 接收返回的 **WDFKEY** 对象的句柄。

如果驱动程序成功打开硬件项，则可以查询该项以获取请求的值。值的名称作为指向字符串的指针传递给当前函数。但是，KMDF 查询方法

