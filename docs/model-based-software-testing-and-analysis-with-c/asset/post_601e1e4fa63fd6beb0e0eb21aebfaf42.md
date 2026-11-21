
```
ClientSocket(),
ClientConnect(),
ServerAccept(),
ServerSend(double("100")),
ClientReceive_Start(),
ClientReceive_Finish(double("100")),
ServerSend(double("99.99")),
ClientReceive_Start(),
ClientReceive_Finish(double("99"))
)
)
```

The message indicates that this test failed because the value 99 returned by the client's receive method differs from the expected return value automatically 99.9 computed by the model program. The tool reports execution of the automatically generated test run in a syntax that is easy to understand but differs from that of C#. This syntax expresses the tool's internal representation of method calls and returns as data structures called terms, which provide advantages that we will explain in chapters to come. Be assured that you will write model programs and program the tools in ordinary C#.

This chapter has described the effects of a trivial defect in the code, a mere typographical error. We also have analysis methods that can detect the deeper errors that arise during specification or design, as we shall see in the next chapter.

### 2.13 Exercises

- 1. (Libraries, applications). Write new server and client programs, Probe and Sampler, that use our Server and Client classes, respectively. In this protocol, the server starts first, and waits for a connection from a client. The server responds by immediately sending back the temperature, then closing the connection. The client reads the temperature, and exits. The server may wait for another client to connect, or it may also exit.
- 2. (Libraries). Consider the choice of the double type for the datum parameter of Server.Send and the return type of Client.Receive. Did this choice contribute to the failures (Section 2.9)? What alternatives might have been chosen? Discuss the implications of library design for unit testing.
- 3. (Alternatives to unit testing). The defect discussed in this chapter was not exposed by the unit tests, but evidence of failures appeared in the application program output (Section 2.9). Could you write software to detect such failures automatically? Discuss the advantages and disadvantages of unit testing, compared to analyzing log files, for detecting defects.

## 3 Why We Need Model-Based Analysis

This chapter demonstrates why we need model-based analysis. We exhibit a program with design errors that cause safety violations (where the program reaches forbidden states), deadlocks (where the program seems to stop running and stops responding to events), and livelocks (where the program cycles endlessly but can't make progress). We preview our analysis and visualization techniques and show how they can reveal the design errors, even before beginning any testing.

### 3.1 Reactive system

Suppose we are developing a process control program that runs on an embedded computer connected to sensors, timers, and a supervisor program (Figure 3.1). The temperature monitor discussed in Chapter 2 could be a component of this system; here we consider a higher level of integration. This is a reactive system that responds to events in its environment. In this chapter we consider just one of its features: the temperature-calibration factor. The controlled process depends on the temperature. In order to control the process accurately, the control program must obtain a temperature reading from a sensor and use it to compute the calibration factor. The calibration factor is then used in subsequent process control computations (which we do not discuss here).

The temperature in the process can change continuously, so the control program must sample the temperature often. The control program frequently polls the sensor (requests a sample). The sensor usually responds with a message that contains the most recently measured temperature. We distinguish controllable actions that the program commands from observable actions that originate in the attached equipment. All that the program can do in regard to observable actions is to wait for them (and observe them). Polling is a controllable action and message arrival is an observable action. Observable actions are prefixed with a question mark ? in Figure 3.1. A reactive system is any system that includes observable actions. Sometimes reactive systems are called *event-driven systems*. Reactive systems include embedded control systems, operating systems, and most user interfaces. Reactive systems contrast with *closed systems*, where all actions are controllable.

![](img/7e12713effe728945bb223d2587b52e8_50_0.png)

Figure 3.1. Process controller, a reactive system.

The supervisor program, acting on its own schedule, frequently commands the control program to compute the calibration factor. The control program responds by computing the calibration with the most recently obtained temperature sample. The arrival of a calibrate command is another observable action. The control program cannot predict which observable action will occur next, or when it will occur. Observable actions are *nondeterministic*.

The control program schedules each polling action by starting a timer (a controllable action); when the timer times out (an observable action), the program polls the sensor (controllable) and begins waiting for a message. When the message arrives (observable), the program starts the timer again and the cycle begins over. The interval that the timer waits before timing out determines the approximate frequency at which polling occurs. It is not required that polling be exactly periodic.

The control program should continue working despite occasional faulty behavior by the sensor. It is possible that the sensor may not respond when polled. In order to prevent waiting indefinitely for an unresponsive sensor, each time the program polls, it starts the timer again (a controllable action). After some time, either a message arrives (an observable action) or the timer times out (another observable action); this is another example of nondeterminism. If the time-out occurs, the control program commands the sensor to reset, which may clear the problem. If it does, the sensor sends back a message with a temperature sample.

It is possible that a faulty sensor may report an incorrect temperature. The control program attempts to detect this. The temperature may vary over a wide range, so a simple check that the temperature lies within this range would not be sound; an incorrect temperature might be accepted. Instead, we rely on the fact that the temperature in this system cannot change too rapidly. We require that each temperature sample be close to the previous sample. If a sample differs from the previous sample by more than a particular tolerance, then the sensor is considered to be faulty and no more samples are requested. Instead, the control program commands the sensor to reset. If the sensor responds by sending back an acceptable temperature that is close to the last good sample, the sensor is considered to be working correctly again and the control program resumes polling. The control program must not compute a calibration factor with a temperature sample that is considered erroneous, because that would result in controlling the process with an incorrect calibration factor, which could have serious consequences. We have a safety requirement which stipulates that the controller must not do anything bad: the program must not compute a calibration factor with an erroneous temperature sample. We also have a liveness requirement which stipulates that the controller must do something good: the controller must respond to a command by calculating the calibration factor (except where this would violate the safety requirement).

### 3.2 Implementation

Our control program uses a typical strategy for implementing reactive programs (Figures 3.2–3.6). The observable actions are implemented by events, and the controllable actions are implemented by methods called handlers. The program waits for an observable action. When one occurs, the program executes a dispatcher, code that selects a handler, and then executes the handler selected by the dispatcher. When the handler returns, the program waits again for the next observable action.

We divide our control program into two classes. The Controller class is a library that contains the dispatcher and the handlers (Figures 3.2–3.4). It is largely independent of any operating system or framework. We also provide a simulator application, so we can experiment with the control program design on any computer that provides the .NET framework. The simulator substitutes for the much more elaborate support (including device drivers, etc.) needed by the actual control program. The simulator class is an application that generates the events that implement our observable actions (Figures 3.5 and 3.6). It also provides a rudimentary user interface so we can raise events by clicking buttons on a form.

Our simulator uses C# events and the .NET framework, in particular the event machinery provided by the System.Windows.Forms namespace. For example, in our Simulator class, c_timer is the .NET timer and c_timer.Tick is its Tick event (Figure 3.5). The statement

```
c_timer.Tick += new EventHandler(timer_Tick);
```
