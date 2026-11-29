
## Listing 5.1 Declaration of a Driver's Callback Object

```cpp
class CMyDriver : public Unknown, public IDriverEntry
{
private:
    IDriverEntry * QueryIDriverEntry (VOID)
    {
        AddRef();
        return static_cast<IDriverEntry*>(this);
    }
    HRESULT initialize(VOID);
public:
    static HRESULT CreateInstance(__out PCMyDriver *Driver);
    virtual HRESULT STDMETHODCALLTYPE OnInitialize(__in
        IWDFDriver *FxWdfDriver)
    {
        UNREFERENCED_PARAMETER (FxWdfDriver);
        return S_OK;
    }
    virtual HRESULT STDMETHODCALLTYPE OnDeviceAdd(
        __in IWDFDriver *FxWdfDriver,
        __in IWDFDeviceInitialize *FxDeviceInit);
    virtual VOID STDMETHODCALLTYPE OnInitialize(
        __in IWDFDriver *FxWdfDriver)
    {
        UNREFERENCED_PARAMETER(FxWdfDriver);
        return;
    }
    virtual ULONG STDMETHODCALLTYPE AddRef (VOID)
    {
        return __super::AddRef();
    }
    virtual ULONG STDMETHODCALLTYPE Release(VOID)
    {
        return __super::Release();
    }
    virtual HRESULT STDMETHODCALLTYPE QueryInterface(
        __in REFIID InterfaceId,
        __deref_out PVOID *Object
    );
};
```

IUnknown is the core COM interface; it is exposed by every COM object and is essential to the object's operation. The approach that is used by the UMDF sample code is to have an IUnknown base class, called CUnknown, plus an implementation for each exposed interface that inherits from the base class.

## 5.3.4.2 Implementing AddRef and Release

Reference counting is arguably the key task of IUnknown. Normally, a single reference count is maintained for the object as a whole. The following are some recommendations for handling AddRef and Release:

- Have the interface-specific implementations pass their calls to the base implementation and let it handle incrementing or decrementing the reference count for the object.
- Use InterlockedIncrement and InterlockedDecrement to modify the reference count. This eliminates the possibility of a race condition.
- After the Release method decrements the reference count, check to see whether the count has gone to zero. If so, there are no outstanding interface pointers and you can use delete to destroy the object.
- Both AddRef and Release return the current reference count. Use this for debugging purposes.

## 5.3.5 Implementing QueryInterface

QueryInterface is the fundamental mechanism by which a COM object provides pointers to its interfaces. It responds to a client's request by returning the specified interface pointer. The following are some recommendations for QueryInterface:

- QueryInterface must check the incoming IID to see if the request is for a supported interface. IsEqualIID is a utility function declared in guiddef.h that simplifies comparing IIDs.
- If the object supports the requested interface, QueryInterface calls AddRef to increment the object's reference count and returns the requested interface pointer. To return the pointer, QueryInterface casts a this pointer to the requested interface type. This cast is required because of the way in which C++ handles multiple inheritances.
- When a client queries for IUnknown, an object must always return the same IUnknown pointer regardless of which interface QueryInterface is called from.

The basic process of implementing UMDF callback interfaces is similar to IUnknown. Most of the implementation details are governed by the requirements of the individual methods.

## PART III

## KERNEL MODE DRIVERS

This page intentionally left blank

## Windows 7 Kernel Mode Drivers Overview and Operations

The Kernel Mode Driver Framework (KMDF) is an infrastructure for developing Kernel Mode Drivers. It provides a C-language device-driver interface (DDI) and can be used to create drivers for Windows 7. In essence, the framework is a skeletal device driver that can be customized for specific devices. KMDF implements code to handle common driver requirements. Drivers customize the framework by setting object properties, registering callbacks to be notified of important events, and including code only for features that are unique to their device.

KMDF provides a well-defined object model and controls the lifetime of objects and memory allocations. Objects are organized hierarchically in a parent/child model, and important driver data structures are maintained by KMDF instead of by the driver.

This chapter provides an introduction to the architecture and features of KMDF and to the requirements for drivers that use KMDF (sometimes called KMDF-based drivers or simply KMDF drivers).

As we covered in Part II, the Windows Driver Foundation (WDF) also includes a User Mode Driver Framework (UMDF). If your device does not handle interrupts, perform direct memory access (DMA), or require other kernel mode resources such as nonpaged pool memory, you should consider writing a User Mode Driver instead.

### 6.1 KMDF Supported Devices

KMDF was designed to replace the Windows Driver Model (WDM). The initial KMDF release supports most of the same devices and device classes as WDM, except in those that are currently supported by miniport models. Table 6.1 lists the device and driver types that KMDF supports.

### Table 6.1 Devices and Driver Types That KMDF Supports

| Device or Driver Type | Existing Driver Model | Comments |
| :--- | :--- | :--- |
| Control and non-Plug and Play drivers | Legacy | Supported |
| IEEE 1394 client drivers | Depends on device class | Supported for devices that do not conform to existing device class specifications |
| ISA, PCI, PCMCIA, and secure digital (SD) devices | WDM driver | Supported, if device class or port drivers do not provide the driver dispatch functions |
| NDIS protocol drivers | WDM upper edge and NDIS lower edge | Supported |
| NDIS WDM drivers | NDIS upper edge and WDM lower edge | Supported |
| SoftModem drivers | WDM driver with upper Edge support for TAPI Interface | Supported |
| Storage class drivers and filter drivers | WDM driver | Supported |
| Transport driver interface (TDI) client drivers | Generic WDM driver | Supported |
| USB client drivers | Depends on device class | Supported |
| Winsock client drivers | WDM driver with a callback interface for device-specific requests | Supported |

In general, KMDF supports drivers that conform to WDM, supply entry points for the major I/O dispatch routines, and handle I/O request packets (IRPs). For some device types, device class and port drivers supply driver dispatch functions and call back to a miniport driver to handle specific I/O details. Such miniport drivers are essentially callback libraries and are not currently supported by KMDF. In addition, KMDF does not support device types that use the Windows imaging architecture (WIA).

### 6.2 KMDF Components

KMDF is distributed as part of the Windows Driver Kit (WDK) and consists of header files, libraries, sample drivers, development tools, public debugging symbols, and tracing format files. By default, KMDF is installed in the WDF subdirectory of the WDK root installation directory. KMDF-based drivers are built in the WDK build environment. Table 6.2 lists the KMDF components that are installed as part of WDF.

### Table 6.2 KMDF Component Names

| Component | Location | Description |
|---|---|---|
| Header files | wdf\inc | Header files required to build KMDF drivers |
| Libraries | wdf\lib | Libraries for x86, x64, and Intel Itanium architectures |
| Sample drivers | wdf\src | Sample drivers for numerous device types; most are ported from Windows Device Kit (DDK) WDM samples |
| Tools | wdf\bin | Tools for testing, debugging, and installing drivers, includes the redistributable KMDF co-installer, WdfCoInstaller.dll |
| Debugging symbols | wdf\symbols | Public symbol database (.pdb) files for KMDF libraries and co-installer for checked and free builds |
| Tracing format files | wdf\tracing | Trace format files for the trace messages generated by KMDF libraries and co-installer |
