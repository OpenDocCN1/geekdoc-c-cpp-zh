To get detailed information, call one of the debugger extensions. One useful WDF debugger extension is !wdfdriverinfo, which returns general information about the driver. It takes the name of the driver as a required argument plus a flag that controls exactly what data is returned. 0xF0 returns essentially everything. The following example shows the output from !wdfdriverinfo for Featured Toaster:

```
kd> !wdfdriverinfo wdfeatured 0xf0
Default driver image name: wdffeatured
WDF runtime image name: Wdf01000
FxDriverGlobals 0x8293a3c0
WdfBindInfo 0xf7799bbc
Version v1.0 build (1234)
Driver Handles:
WDFDRIVER 0x7d6494f8 dt FxDriver 0x829b6b00
WDFDEVICE 0x7d651e58 dt FxDevice 0x82b1ea70
Context 82b1ec30
Cleanup f7992dc0
WDF INTERNAL dt FxDefaultIrpHandler 0x82aca158
WDF INTERNAL dt FxPkgGeneral 0x829e8160
WDF INTERNAL dt FxWmiIrpHandler 0x82a8a6c0
WDF INTERNAL dt FxPkgIo 0x82b1cef0
WDFQUEUE 0x7d6e1250 dt FxIoQueue 0x82b1eda8
WDFQUEUE 0x7d552720 dt FxIoQueue 0x82aad8d8
WDF INTERNAL dt FxPkgFdo 0x82aa9d50
WFDCMRESILIST 0x7d4e6340 dt FxCmResList 0x82b19cb8
WFDCMRESILIST 0x7d4e61e0 dt FxCmResList 0x82b21e88
WDFCHILDLIST 0x7d639ba8 dt FxChildList 0x829c6450
WDFIOTARGET 0x7d646d28 dt FxIoTarget 0x82999d20
WDF INTERNAL dt FxWmiProvider 0x829b6698
WDF INTERNAL dt FxWmiInstanceExternal 0x82b1e098
WDFWMIPROVIDER 0x7d640988 dt FxWmiProvider 0x829bb7f0
WDFWMIINSTANCE 0x7d560080 dt FxWmiInstanceExternal 0x82a9ef78
Context 82a9ffe8
WDFWMIPROVIDER 0x7d6436e0 dt FxWmiProvider 0x829c9298
WDFWMIINSTANCE 0x7d550d78 dt FxWmiInstanceExternal 0x82a2af28
WDFWMIPROVIDER 0x7d6432a8 dt FxWmiProvider 0x829bcd50
WDFWMIINSTANCE 0x7d5295e0 dt FxWmiInstanceExternal 0x82a6a1e8
Context 92ad6498
WDFILOBJECT 0x7d4edc18 dt FxFileObject 0x82b123e0
```

Many debugger commands and extensions require a handle to an object. For example, !wdfrequest takes a WDFREQUEST object handle