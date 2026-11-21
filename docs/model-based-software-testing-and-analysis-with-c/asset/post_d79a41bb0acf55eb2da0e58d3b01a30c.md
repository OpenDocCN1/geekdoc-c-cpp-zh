
```
using System; // Math for Abs in CheckMessage
using NModel;
using NModel.Attributes;
using NModel.Execution;

namespace Reactive
{
    static class Controller
    {
        // Types from implementation
        enum ControlEvent { Timeout, Message, Command, Exit }
        enum WaitFor { Timeout, Message }
        enum Sensor { OK, Error }

        // Types added for model
        enum Phase { WaitForEvent, HandleEvent }

        // Control state from implementation
        static ControlEvent cevent = ControlEvent.Timeout;
        static WaitFor waitfor = WaitFor.Timeout; // enable Reset
        static Sensor sensor = Sensor.Error; // enable Reset

        // Control state added for model

        // Alternate between waiting for events and handling events
        static Phase phase = Phase.WaitForEvent;

        // Model the timer and the sensor
        static bool TimeoutScheduled = true;
        static bool MessageRequested = false;

        // Data state from implementation
        static string buffer = OutOfRange;
        static double previous = Uninitialized;

        // Constants
        const string InRange = "99.9"; // for buffer
        const string OutOfRange = "999.9"; // for buffer
        const double Uninitialized = double.MaxValue; // for previous

        // continued ...
```

Figure 5.12. Reactive system: model program (part 1).

```
```
// ... Reactive system model program, continued
```

```
// Actions and enabling conditions for Controller, from implementation
```

```
static bool ResetEnabled()
{
    return (cevent == ControlEvent.Timeout
        && waitfor == WaitFor.Timeout
        && sensor == Sensor.Error
        && phase == Phase.HandleEvent);
}
```

[Action]

```
static void Reset()
{
    ResetSensor(); // send reset command to sensor
    StartTimer(); // wait for message from sensor
    waitfor = WaitFor.Message;
    phase = Phase.WaitForEvent;
}
```

```
static bool PollEnabled()
{
    return (cevent == ControlEvent.Timeout
        && waitfor == WaitFor.Timeout
        && sensor == Sensor.OK
        && phase == Phase.HandleEvent);
}
```

[Action]

```
static void Poll()
{
    PollSensor(); // send poll command to sensor
    StartTimer(); // wait for message from sensor
    waitfor = WaitFor.Message;
    phase = Phase.WaitForEvent;
}
```

```
// continued ...
```

Figure 5.13. Reactive system: model program (part 2).

```
```
// ... Reactive system model program, continued

static bool CalibrateEnabled()
{
    return (cevent == ControlEvent.Command
        && waitfor == WaitFor.Timeout
        && sensor == Sensor.OK
        && phase == Phase.HandleEvent);
}

[Action]
static void Calibrate()
{
    double data = double.Parse(buffer);
    phase = Phase.WaitForEvent;
}

static bool CheckMessageEnabled()
{
    return (cevent == ControlEvent.Message
        && waitfor == WaitFor.Message
        && phase == Phase.HandleEvent);
}

[Action]
static void CheckMessage()
{
    double tol = 5.0;
    try {
        double data = double.Parse(buffer);
        if (previous == double.MaxValue) previous = data; // initialize
        if (Math.Abs(data - previous) < tol) {
            previous = data;
            sensor = Sensor.OK;
        }
        else sensor = Sensor.Error; // retain old previous
    }
    catch {
        sensor = Sensor.Error;
    }
    CancelTimer(); // cancel messageTimeout
    StartTimer(); // wait for next time to poll
    waitfor = WaitFor.Timeout;
    phase = Phase.WaitForEvent;
}

// continued ...
```

Figure 5.14. Reactive system: model program (part 3).

```
```
// ... Reactive system model program, continued

static bool ReportLostMessageEnabled()
{
    return (cevent == ControlEvent.Timeout
        && waitfor == WaitFor.Message
        && sensor == Sensor.OK
        && phase == Phase.HandleEvent);
}

[Action]
static void ReportLostMessage()
{
    StartTimer(); // wait for next time to poll
    waitfor = WaitFor.Timeout;
    phase = Phase.WaitForEvent;
}

// NoHandler is enabled when no other handler is enabled
static bool NoHandlerEnabled()
{
    return (phase == Phase.HandleEvent
        && !ResetEnabled()
        && !PollEnabled()
        && !CalibrateEnabled()
        && !CheckMessageEnabled()
        && !ReportLostMessageEnabled());
}

[Action]
static void NoHandler()
{
    phase = Phase.WaitForEvent;
}

// continued ...
```

Figure 5.15. Reactive system: model program (part 4).

```
```
// ... Reactive system model program, continued

// Actions and enabling conditions for environment, added for model

static bool TimeoutEnabled()
{
    return (!MessageRequested
        && TimeoutScheduled
        && phase == Phase.WaitForEvent);
}

[Action]
static void Timeout()
{
    cevent = ControlEvent.Timeout;
    TimeoutScheduled = false;
    phase = Phase.HandleEvent;
}

static bool TimeoutMsgLostEnabled()
{
    return (MessageRequested
        && TimeoutScheduled
        && phase == Phase.WaitForEvent);
}

[Action]
static void TimeoutMsgLost()
{
    cevent = ControlEvent.Timeout;
    TimeoutScheduled = false;
    phase = Phase.HandleEvent;
    MessageRequested = false;
}

// continued ...
```

Figure 5.16. Reactive system: model program (part 5).

```
```
// ... Reactive system model program, continued

static bool TimeoutMsgLateEnabled()
{
    return (MessageRequested
        && TimeoutScheduled
        && phase == Phase.WaitForEvent);
}

[Action]
static void TimeoutMsgLate()
{
    cevent = ControlEvent.Timeout;
    TimeoutScheduled = false;
    phase = Phase.HandleEvent;
    // MessageRequested remains true, message will arrive later
}

static bool MessageEnabled()
{
    return (MessageRequested
        && phase == Phase.WaitForEvent);
}

// This action has a parameter, must have Domain
[Action]
static void Message([Domain("Messages")] string message)
{
    cevent = ControlEvent.Message;
    buffer = message;
    MessageRequested = false;
    phase = Phase.HandleEvent;
}

static Set<string> Messages()
{
    return new Set<string>(InRange, OutOfRange);
}

// continued ...
```

Figure 5.17. Reactive system: model program (part 6).

```
```
// ... Reactive system model program, continued

static bool CommandEnabled()
{
    return (phase == Phase.WaitForEvent);
}

[Action]
static void Command()
{
    cevent = ControlEvent.Command;
    phase = Phase.HandleEvent;
}

// Helpers for enabling events

static void PollSensor() { MessageRequested = true; }
static void ResetSensor() { MessageRequested = true; }
static void StartTimer() { TimeoutScheduled = true; }
static void CancelTimer() { TimeoutScheduled = false; }
}
```

Figure 5.18. Reactive system: model program (part 7).

delivered. TimeoutMsgLate models what happens when the message is delayed; it leaves MessageRequested == true so the message can be delivered later.

The Message event has a Domain attribute for the Messages method that returns the set containing the two message values, InRange and OutOfRange. This ensures that the buffer and previous data state variables can have only those two values.

The four helper methods PollSensor, ResetSensor, StartTimer, and CancelTimer are called by the handlers. They model commands to the sensor and timer by assigning MessageRequested and TimeoutRequested.

## 5.8 Other languages and tools

The concepts taught in this chapter are common to many model-based testing and analysis systems, not just the library and tools we use. Models store state and execute actions. Models are made simple by slicing and abstraction, and are often finitized before analysis. Models are written by coding action methods with enabling conditions. But other systems often use different vocabulary for the concepts. For example, an action method might be called an *update rule*, an enabling condition is a *guard* or *precondition*, the combination of an action method with its enabling conditions is a *guarded update rule*, and a model program written in this style is a *guarded update program*. Other systems also use different programming languages (or different coding conventions in the same language) for writing the model programs.

## 5.9 Exercises

- 1. Write a simple implementation of the newsreader model program of Section 5.4. Your implementation need not provide any user interface, just provide an API with a method for each action. Describe how you implemented the enabling conditions, and explain your rationale.

- 2. Write and execute unit tests for your implementation that execute the runs simulated in Section 5.5. How does your implementation handle the second run, where the last action is not enabled?

- 3. Create a version of your newsreader implementation that contains a defect in (your implementation of) an enabling condition. Write a unit test that exposes the defect.

- 4. Create a version of your newsreader implementation that contains a defect in (your implementation of) an action method. Write a unit test that exposes the defect.

- 5. Revise the reactive system model program of Section 5.7 to correct the design errors. This version should have no unsafe states and no dead states. In other words, model the implementation you wrote in Chapter 3, Exercise 3. Hint: use the design rules given in Section 3.6.

Save the programs you wrote for these exercises to use in exercises in chapters to come.
