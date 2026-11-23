By no means is the Simulator the only tool you should use for testing your app. Although the Simulator is great for testing some things, it lacks in other areas. Not all applications that are available on a physical iOS device are available within the Simulator. Besides that, memory, performance, accelerometer, and camera functionality cannot be tested reliably in the Simulator.

One nice feature of the iOS Simulator is the ability to test various iOS versions, as shown in Figure 7-15.

![](bbox=[0.09, 0.255, 0.68, 0.44])

FIGURE 7-15: iOS Simulator version options

> The iOS Simulator is not an emulator. An emulator tries to mimic the behavior of a real device. The iOS Simulator simulates real behavior of the iOS device, but relies on various libraries that are installed on the Mac, such as QuickTime, to perform renderings so that it looks like an actual iPhone. Applications that are deployed to the iOS Simulator are compiled to x86 code, whereas on a real iOS device the code would be compiled to ARM-based code.

# Debugging Code

As with many modern-day IDEs, Apple and the xCode team have put a great deal of time and effort into creating a set of tools to aid developers in their quest for hunting bugs.

When it boils down to it, developers want tools that make their life easier — tools to step through the code, view log messages, as well as see the state of their variables. Xcode provides tools for these features, and much more.