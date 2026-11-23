```
interface IWelcome : IDispatch {
    [id(0x60020000)]
    HRESULT Welcome(
        [in] BSTR name,
        [out, retval] BSTR* pRetVal);
};
[
    odl,
    uuid(AED00E6F-3A60-3E8B-8974-1556096350CB),
    version(1.0),
    dual,
    oleautomation,
    custom(0F21F359-AB84-41E8-9A78-36D10B662F9,
    "Mrox.ProcSharp.Interop.Server.IMath")
]
interface IMath : IDispatch {
    [id(0x60020000)]
    HRESULT Add(
        [in] long val1,
        [in] long val2,
        [out, retval] long* pRetVal);
    [id(0x60020001)]
    HRESULT Sub(
        [in] long val1,
        [in] long val2,
        [out, retval] long* pRetVal);
};
```

The coclass section marks the COM object itself. The uuid in the header is the CLSID used to instantiate the object. The class DotnetComponent supports the interfaces _DotnetComponent, _Object, IWelcome, and IMath. _Object is defined in the file mscorlib.tlb included in an earlier code section and offers the methods of the base class object. The default interface of the component is _DotnetComponent, which is defined after the coclass section. It is a dispatch interface. In the interface declaration, it is marked as dual, but because coclasses are included, it is a dispatch interface. With this interface, it is possible to access all methods of the component using late binding.

```
[
    uuid(27B7B844-1147-33AC-9233-C0F51121DAAA),
    version(1.0),
    custom(0F21F359-AB84-41E8-9A78-36D10B662F9,
    "Mrox.ProcSharp.Interop.Server.DotnetComponent")
]
coclass DotnetComponent {
    [default] interface _DotnetComponent;
    interface _Object;
    interface IWelcome;
    interface IMath;
};
[
    odl,
    uuid(2B361C8F-61F7-3E84-87B2-EA852144046D),
    hidden,
    dual,
    oleautomation,
    custom(0F21F359-AB84-41E8-9A78-36D10B662F9,
    "Mrox.ProcSharp.Interop.Server.DotnetComponent")
]
interface _DotnetComponent : IDispatch {
};
```