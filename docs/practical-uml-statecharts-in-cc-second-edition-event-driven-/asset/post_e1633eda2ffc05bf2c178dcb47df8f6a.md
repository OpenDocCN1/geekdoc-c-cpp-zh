
To further maximize the amount of data collected in the trace buffer, the target-resident component typically applies some form of data compression to squeeze more trace information into the buffer and to minimize the bandwidth required to uplink the data to the host.

However, perhaps the most important characteristic of a flexible software-tracing system is the separation of trace logging (_what_ information is being traced) from the data transmission mechanism (_how_ and _when_ exactly the data is sent to the host). This separation of concerns allows the transmissions to occur in the least time-critical paths of the code, such as the idle loop. Furthermore, clients should be able to employ any data transmission mechanism available on the target, meaning both the physical transport layer (e.g., serial port, SPI, USB, Ethernet, etc.) as well as implementation strategy (polling, interrupt, DMA, etc.). The tracing facility should tolerate and be able to detect any RAM buffer overruns due to bursts of tracing data production rate or insufficient transmission rate to the host.

Finally, the tracing facility must allow consolidating data from all parts of the system, including concurrently executing threads and interrupts. This means that the instrumentation facilities must be reentrant (i.e., both thread-safe and interrupt-safe). Also, to be able to correlate all this data, most tracing systems provide precise _timestamping_ of the trace records.

## 11.2 Quantum Spy Software-Tracing System

As I mentioned in the introduction to this chapter, software tracing is especially effective and powerful in combination with the event-driven active object computing model (see Chapter 6). A running application built of active objects is a highly structured affair where all important system interactions funnel through the real-time framework and the state-machine engine. This offers a unique opportunity to instrument these relatively small parts of the overall code to gain unprecedented insight into the entire system.

Quantum Spy is a software-tracing system that enables live monitoring of event-driven QP applications with minimal target system resources and without stopping or significantly slowing down the code. The Quantum Spy system consists of the target-resident component, called QS, and the application running on a host workstation, called QSPY.

Many operating systems provide software-tracing capabilities. However, Quantum Spy takes software tracing to the entirely *new level*. Due to inversion of control, an instrumented state machine framework, as opposed to merely an RTOS, is capable of providing incomparably more comprehensive information about the running system, even without adding any instrumentation to the application code. For example, the QS trace data is thorough enough to produce complete sequence diagrams and detailed state machine activity for all state machines in the system. You can selectively monitor all event exchanges, event queues, event pools, and time events because all these elements are controlled by the framework. Additionally, if you use one of the kernels built into QP (the vanilla kernel or the preemptive QK kernel), you can obtain all the data available to a traditional RTOS as well, such as context switches and mutex activity.

### 11.2.1 Example of a Software-Tracing Session

To show you how software-tracing works in practice, I present an example of a software-tracing session. I use the dining philosophers problem (DPP) test application, which I introduced in Chapter 9. All versions of the DPP application included in the code accompanying this book contain the QS instrumentation. The tracing instrumentation becomes active when you build the “Spy” configuration.

Figure 11.2 shows how to collect the software trace data from the QK/DOS version of the DPP application located in the directory `<qp>/qpc/examples/80x86/qk\cpp101\1\dpp\spy\dpp-spy.exe`. You can rebuild the “Spy” configuration by loading the `DPP-SPY.PRJ` project into the Turbo C++ IDE. You need to run the `DPP-SPY.EXE` executable on a target PC with a serial port. You connect the serial port of the target machine to the serial port of a Windows or a Linux host workstation via a NULL-modem cable. On the host workstation, you need to start the QSPY host application that decompresses and visualizes the QS trace data.

The Windows executable of the QSPY host application is located in the directory `<qp>/qpc/tools/qspy/win32/vc2005/Release\`. Assuming that this directory is your current directory or is in your path, you invoke this console application by typing the following command at the command prompt:

```
`qspy -c COM1 -b 115200`
```

The first command-line parameter `-c COM1` tells the QSPY host application to receive the trace data from COM1. If your target is connected to a different COM port, you need to adjust the COM number. The second parameter configures the baud rate of the serial port to 115200.

> **NOTE**
> 
> In the particular case of a Windows PC, you can use the same machine as the target and the host at the same time. You need to use a machine with two serial ports, which you connect with a NULL modem cable. You can use one serial port for the DPP target application running in a DOS-window and the other for the QSPY host application.

You might also use a Linux host machine. In case of Linux, you must first build the executable by running the Makefile located in the directory `<qp>/qpc/tools/qspy/linux/gnu/`. You invoke the Linux executable by typing the following command at the command prompt:

```
qspy -c /dev/ttyS0 -b 115200
```

The first parameter `-c /dev/ttyS0` tells the QSPY application to receive the trace data from the ttyS0 serial device. If you connected a different serial port to the target, you need to adjust the ttyS number.

As I mentioned before, all DPP applications included in the code accompanying this book are instrumented for software tracing, and I encourage you to try them all. For example, you can collect trace data from the EV-LM3S811 board (see Figure 11.1). The EV-LM3S811 board sends the QS trace data through the UART0 connected to the Virtual COM Port (VCP) provided by the USB debugger, so the QSPY host application can conveniently receive the trace data on the host PC. No additional serial cable is needed.

### 11.2.2 The Human-Readable Trace Output

The QSPY host application is just a simple console-type program without any fancy user interface. QSPY application displays the trace data in a human-readable textual format. Listing 11.1 shows fragments of such a data log generated from the DOS/QK version of the DPP application.

**NOTE**

The QSPY host application supports also exporting data to the powerful MATLAB environment, as described in Section 11.5. MATLAB is a registered trademark of The Mathworks, Inc.

```
Listing 11.1 Fragments of the software trace log from the DOS/QK version of the DPP application

qspy host application 3.5.00
Copyright (c) Quantum Leaps, LLC.
Mon Feb 25 12:20:11 2008

~7 4
~0 4
~P 4
~5 1
~B 2
~Q 1
~P 2
~B 2
~C 2

Obj :1dc 16CA18DB->1_amlPool$to
Obj :1dc 16CA1900->1_TableQueue$to
Obj :1dc 16CA1914->1_philoQueue$to[0]
...
QI.INIT :Obj#_table Source=QHAN_top Target=Table_serving
=>Init :Obj#_table NewTable=QHAN_serving
0000007046 QFR.kxfrIn: latch#= 1, CurrPri=255
TICK : ctr= 1
000070397 QFR.kxfrIn: latch#= 1, CurrPri=255
0000135566 QFR.kxfrIn: latch#= 1, CurrPri=255
QFR.kxfrIn: ctr= 1
000013558 QFR.kxfrIn: latch#= 1, CurrPri=255
...
0000461789 QFR.kxfrIn: latch#= 1, CurrPri=255
TICK : ctr= 1
T.E.OBJ: Obj#_philo[1]: timRxRtt Actel_philo[1]
...
0000461797 AO.PPOB: Obj#_philo[1]: timSig=SIG#MYOBJ_SIG Actel=1 philo[1]
0000461808 AO.PPOB: Obj#_philo[1]: Evt(Sig=TIMEOUT_SIG, Pool=0, Ref= 0) Queue(nUsed= 5, nMax= 5)
0000461824 QFR.kxfrIn: latch#= 1, CurrPri=255
0000461836 AO.GET: Actv=1 philo[1] Evt(Sig=TIMEOUT_SIG, Pool=0, Ref= 0)
0000461850 NEW : Evt(Sig=HUNGRY_SIG, size= 3)
0000461862 MP.GET : obj#_amlPool$t0 nFree= 9 nMins= 9
0000461874 AO.PPOB: Obj#_table Evt(Sig=HUNGRY_SIG, Pool=1, Ref= 0) Queue(nUsed= 5, nMax= 5)
0000461886 AO.GET: Actv=1 table Evt(Sig=HUNGRY_SIG, Pool=1, Ref= 1)
0000461898 NEW : Evt(Sig=EAT_SIG, size= 3)
0000461913 PUBLISH : Evt(Sig=EAT_SIG, nSubs= 8
0000461929 PUBLISH : Evt(Sig=EAT_SIG, Pool=1, Ref= 0)
0000461941 AO.PPOB: Obj#_philo[4] Evt(Sig=EAT_SIG, Pool=1, Ref= 1) Queue(nUsed= 5, nMax= 5)
0000461953 AO.PPOB: Obj#_philo[0] Evt(Sig=EAT_SIG, Pool=1, Ref= 2) Queue(nUsed= 5, nMax= 5)
0000461965 AO.PPOB: Obj#_philo[2] Evt(Sig=EAT_SIG, Pool=1, Ref= 3) Queue(nUsed= 5, nMax= 5)
0000461977 AO.PPOB: Obj#_philo[3] Evt(Sig=EAT_SIG, Pool=1, Ref= 4) Queue(nUsed= 5, nMax= 5)
0000461987 AO.PPOB: Obj#_philo[0] Evt(Sig=EAT_SIG, Pool=1, Ref= 5) Queue(nUsed= 5, nMax= 5)
0000462001 GC.RTT : Evt(Sig=EAT_SIG, Pool=1, Ref= 5)
0000462002 GC.RTT : Evt(Sig=EAT_SIG, Source=Table_serving
0000462010 Intern : Obj#_philo[4] Evt(Sig=EAT_SIG, Pool=1, Ref= 4)
0000462042 MP.PUT : obj#_amlPool$t0 nFree= 9
0000462042 MP.PUT : obj#_amlPool$t0 nFree= 9
0000462054 AO.GET: Actv=1 philo[4] Evt(Sig=EAT_SIG, Pool=1, Ref= 5)
0000462065 Intern : Obj#_philo[4] Sig=EAT_SIG Source=Philo_thinking
0000462077 GC-ATT : Evt(Sig=EAT_SIG, Pool=1, Ref= 4)
0000462089 AO.GET: Actv=1 philo[3] Evt(Sig=EAT_SIG, Pool=1, Ref= 4)
0000462101 Intern : Obj#_philo[3] Sig=EAT_SIG Source=Philo_thinking
```
