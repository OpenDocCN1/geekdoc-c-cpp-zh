methods. The CComCoClass class creates a factory that instantiates objects of the template argument, which here is CComDemo. IDispatchImpl offers an implementation of the methods from the IDispatch interface.

With the macros that are surrounded by BEGIN_COM_MAP and END_COM_MAP, a map is created to define all the COM interfaces that are implemented by the COM class. This map is used by the implementation of the QueryInterface method (code file CServer/COMDemo.n):

```
class ATL_NO_VTABLE CComDemo:
public CComObjectRootEx<CComSingleThreadModel>,
public CComCoClass<CComDemo, &CLSID_CComDemo>,
public IDispatchImpl<IComWelcome, &IID_IComWelcome, &LIBID_COMDemoServerLib,
/*wMajor =*/ 1, /*wMinor =*/ 0>
{
public:
CComDemo()
{
}
DECLARE_REGISTRY_RESOURCEID(IDR_COMDEMO)
BEGIN_COM_MAP(CComDemo)
COM_INTERFACE_ENTRY(IWelcome)
COM_INTERFACE_ENTRY2(IDispatch)
END_COM_MAP()
DECLARE_PROTECT_FINAL_CONSTRUCT()
HRESULT FinalConstruct()
{
return S_OK;
}
void FinalRelease()
{
}
public:
STDMETHOD(Greeting)(BSTR name, BSTR* message);
};
OBJECT_ENTRY_AUTO(__uuidof(CComDemo), CComDemo)
```

With this class definition, you have to add the second interface, IMath, as well as the methods that are defined with the IMath interface:

```
class ATL_NO_VTABLE CComDemo:
public CComObjectRootEx<CComSingleThreadModel>,
public CComCoClass<CComDemo, &CLSID_CComDemo>,
public IDispatchImpl<IComWelcome, &IID_IComWelcome, &LIBID_COMDemoServerLib,
/*wMajor =*/ 1, /*wMinor =*/ 0>
public IDispatchImpl<IMath, &IID_IMath, &LIBID_COMDemoServerLib, 1, 0>
{
public:
CComDemo()
{
}
DECLARE_REGISTRY_RESOURCEID(IDR_COMDEMO)
```