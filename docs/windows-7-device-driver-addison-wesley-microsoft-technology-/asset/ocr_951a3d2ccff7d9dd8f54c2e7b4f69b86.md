source code, making the fewest possible assumptions about the state of the operating system and the initial state of the driver. As a result, SDV can exercise code in paths that are missed in traditional testing.
SDV includes a set of rules that defines proper interaction between a driver and the operating system kernel. During verification, SDV examines every applicable branch of the driver code and the library code that it uses, and tries to prove that the driver violates the rules. If SDV fails to prove a violation, it reports that the driver complies with the rules and passes the verification.

# 2.11.3 Frameworks Verifier

WDF includes an internal driver verifier that provides framework-specific features that are not currently available in the driver verifier (Verifier.exe). The frameworks verifier provides extensive tracing messages that supply detailed information about activities within the framework. It tracks references to each WDF object and builds a trace that can be sent to the debugger.

In kernel mode, the frameworks verifier checks lock acquisition and hierarchies, and ensures that calls to the framework occur at the correct IRQL. It also verifies correct I/O cancellation and queue usage. It can also simulate low-memory and out-of-memory conditions and test a driver's response to these situations to determine whether the driver responds properly without crashing, hanging, or failing to unload.

In user mode, the frameworks verifier checks for correct use of parameters, validates configurations, and correct responses to events.

# 2.11.4 Trace Logging

Both the KMDF and UMDF support integrated internal trace logging. The following discussions cover this internal trace logging.

The KMDF includes an internal trace logger called the in-flight recorder (IFR), which is based on the Windows Software Trace Preprocessor (WPP). The IFR provides a recent history of events (currently about the last 100 trace events) on a per-driver-instance basis. The trace logs track the progress of IRPs through the framework and the corresponding requests through a driver. Each WDF driver has its own log.

Kernel Mode Drivers can use Event Tracing for Windows (ETW) and WPP software tracing to generate a trace log that contains information