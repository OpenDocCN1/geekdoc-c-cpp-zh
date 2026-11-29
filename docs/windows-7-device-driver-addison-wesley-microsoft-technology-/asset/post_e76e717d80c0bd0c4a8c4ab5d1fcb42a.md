
## S

- semantics, abstract data type, 8-9

- sequential dispatch type
  - I/O queues and, 58
  - KMDF support for, 154, 291-292

- service control manager, 1-2

- Service Processes, 1-2

- serviceability, WDF support for, 37-38

- SetFilter method
  - IDeviceInitialize, 109
  - IWDFDeviceInitialize, 55

- SetLockingConstraint method
  - IWDFDeviceInitialize, 105

- Severity field, HRESULT, 114-115

- Skeleton driver, UMDF
  - as basis for development, 106-110
  - class objects and interfaces, 89-90
  - component object files, 80
  - defined, 42, 88
  - device callback object, 96-106
  - overview of, 88

- small-scale integration (SSI) in software, 11

- software
  - defining objects, 8-9
  - gaining understanding, 10-11
  - on nature of objects, 7-8

- software-only drivers, UMDF supporting, 42

- source code files
  - analysis with PREfast tool, 196-197
  - required files in builds, 184

- sources files
  - required files in builds, 184
  - in Toaster sample, 188-189
  - using Skeleton driver as basis for development, 107

- SOURCES statement, customizing Sources file, 107

- spin locks, in KMDF synchronization, 179-180

- SSI (small-scale integration) in software, 11

- Standard Template Library (STL), UMDF
  - drivers, 112

- Start method, IWDFIoQueue, 60

- startup
  - for functions and filter DOs, 165-166
  - KMDF devices, 164
  - for physical DOs, 166-167
  - self-managed I/O for, 313-314
  - UMDF devices, 71-72

- state machine, 21-22

- state variables, 134

- static analysis, 14

- Static Driver Verifier. See SDV (Static Driver Verifier)

- static testing, KMDF approaches to testing, 196

- STL (Standard Template Library), UMDF
  - drivers, 112

- Stop method, IWDFIoQueue, 60

- StopSynchronously method, IWDFIoQueue, 60

- stream timing loops, kernel-mode drivers for, 42

- string handling, string handling errors in KMDF, 181

- SUCCEEDED macro, HRESULT, 115-117

- Support Processes, 1-2

- surprise removal sequence
  - KMDF devices, 170-172
  - UMDF devices, 74-75

- suspension, of I/O requests, 65-67

- symbols file, KMDF debugging and, 203

- synchronization, KMDF
  - comparing KMDF drivers with WDM drivers, 134
  - execution levels, 177-178, 239
  - interactions of synchronization mechanisms, 179-180
  - issues, 173-175
  - locks, 178-179
  - scope, 175-177
  - scope options, 238
  - setting synchronization scope for Featured Toaster example, 238

- synchronization, UMDF
  - issues, 68-70
  - overview of, 69

- synchronization scope
  - KMDF and, 175-177
  - options for, 238
  - WDF and, 25

- sysattrs, abstract data type, 8-9

- system event log, 269

## T

- TARGETNAME statement, customizing sources file, 107

- targets, I/O
  - creating buffers for I/O requests, 63-64
  - KMDF, 156-157
  - sending I/O requests to, 61-63

- template libraries, UMDF drivers using C++, 112

- testing. See also debugging
  - KMDF approaches to, 196
  - UMDF drivers, 75-77
  - WDF component functions for, 14
  - WDF tools for, 33-38
  - WMI driver support, 269-285

- timers. See watchdog timer

- Traceview tool
  - building, 190
  - installing, 194-196
  - makefile and Makefile.inc, 187-188
  - sources files in, 188-189
  - WinDbg applied to, 205-208

- trace logging
  - KMDF, 198
  - WDF component functions for, 14
  - WDF support for, 36-37
  - WMI, 269-271
  - WPP, 205

- troubleshooting WMI
  - changes in WMI security settings not taking effects, 267
  - driver's WMI events are not being received, 267
  - overview of, 265-268
  - unable to access driver's WMI properties and methods, 266

- device enumeration and startup, 71-72

- device power-down and removal, 72-75

- devices supported, 42

- driver callback interfaces, 47-49

- driver features, 49-51

- driver model, 43-45

- integrated I/O queuing and cancellation, 22-26, 179-180

- interfaces for object types, 19-20

- internal trace logging for, 36-37

- I/O queues, 56-60

- I/O request flow, 51-56

- I/O request objects, 60-67

- KMDF vs., 41

- locks
  - lock, 70

- object model, 45

- objects, 45-47

- overview of, 28, 41

- Plug and Play and power management notification, 70-71

- Plug and Play and power management support, 20-22

- programming drivers for. See programming UMDF drivers

- self-managed I/O, 67-68

- synchronization issues, 68-70

- understanding, 31-32

- WDF component functions for, 14

- WDF driver model, 16-17

- when to use User Mode Drivers, 129

- in Windows kernel, 32-33

- UML (Unified Modeling Language), 10

- UNICODE, counted UNICODE strings, 181

- unit testing, with SDV (Static Driver Verifier), 197

- Unified Modeling Language (UML), 10

- Universal Serial Bus (USB) devices, 42

- UnmarkCancelable_parameter, IWDFIoRequest, 218-219

- UNREFERENCED_PARAMETER macro, 218-219

- up device object, 52

- updates, (UMDF drivers), 77

- USB (Universal Serial Bus) devices, 42

- USB/Echo Driver, UMDF, 42

- USB/Filter driver, UMDF, 42, 88

## U

- UMDF (User Mode Driver Framework), build, test and debug, 75-77

- COM support. See COM (component object model), UMDF support for design goals for WDF, 15

- developing drivers with COM. See COM (component object model), creating UMDF drivers

- device and driver support in WDF, 15-16

- USB/FX2_Driver, UMDF, 42

- User Mode DDI, 33

- User Mode Driver Framework. See UMDF

- (User Mode Driver Framework)

- user mode drivers
  - host process, 44-45
  - when to Use User Mode Drivers, 129

- umdgen.exe, 258

## V

- values, of data types vs. abstract data types, 8

- VB.NET programming language, 9

- verification, using Static Driver Verifier
  - for, 35-36

- Verifier, KMDF, 198

- versions
  - KMDF drivers and, 208-209
  - UMDF drivers and, 77
  - WDF driver model including, 16
  - WDF support for, 14, 37-38

- VTable pointers, COM, 114

## W

- wait locks, in KMDF synchronization, 179

- wake signal support, 251-252

- watchdog timer
  - code for deleting watchdog timer, 320-321
  - code for restarting watchdog timer, 319-320
  - code for setting self-managed I/O callbacks, 315-316
  - code for starting watchdog timer, 317
  - code for stopping watchdog timer, 318
  - implementing watchdog timers, 315
  - for self-managed I/O, 312-313
  - self-managed I/O device startup and restart, 313-314
  - self-managed I/O during device power down and removal, 314

- Whistler, testing WMI support, 268

- WDF (Windows Driver Foundation)
  - co-install DLL, 191
  - component functions, 13-14
  - defined, 3
  - design goals for, 14-15
  - device and driver support in, 15-16
  - driver frameworks, 25-32
  - driver model, 16-17
  - execution levels, 177-178
  - installation package, 190
  - integrated I/O queuing and cancellation, 22-26, 88
  - KMDF driver samples listed by device usage, 213-214
  - KMDF driver samples listed by features supported, 215-216
  - KMDF driver samples listed by name, 211-212
  - locks, 175-179
  - object model, 17-20
  - obtaining interface on UMDF object, 117-118
  - Plug and Play and power management support, 20-22, 163
  - synchronization scope, 175-177
  - Windows kernel, 32-33
  - WMI requests for kernel mode drivers only, 27

- WDF (Windows Driver Foundation), development and testing tools
  - debugger extensions, 37
  - defined, 13
  - frameworks verifier, 36
  - overview of, 33-34
  - PnP/Start debugging tool, 34-35
  - serviceability and versioning, 37-38
  - Static Driver Verifier (SDV), 35-36
  - trace logging, 36-37

- Wdf section, INF file, 76

- WDF_OBJECT_QUEUE_CONFIG, 223

- WdfDefault, 54-55

- WDFDEVICE
  - creating and initializing, 227, 316-317
  - initializing context area and attributes for, 229-231
  - KMDF driver structure and concepts, 219

- WDFDRIVER
  - driver structure and concepts, 219
  - creating, 226
  - KMDF driver structure and concepts, 219
  - as root object of KMDF object model, 141

- WDFINTERRUPT, 274

- WDFINTERRUPT object, 156-157

- WdfKd.dll, 37

- WDFMEMORY object, 155-158

- WDFQUEUE object, 152, 219

- WDFREQUEST object, 154, 224

- WdfTime, 54-55
