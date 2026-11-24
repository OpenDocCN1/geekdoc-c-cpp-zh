# Lab Scenario

![](bbox=[0.2, 0.16, 0.87, 0.51])

Fabrikam, Inc. produces a range of highly sensitive measuring devices that can repeatedly measure objects and capture data. These devices can be used to detect minuscule changes in objects over time. A measuring device monitors and measures one specific aspect of an object, such as its mass, its size in a given dimension (height, width, or length), or its distance from the measuring device. The data can be captured in metric or imperial units, and the device can convert the data that it has captured between the metric and imperial scales.

You have been asked to implement the software to drive these measuring devices.

# Exercise 1: Defining an Interface

In this exercise, you will define an interface called IMeasuringDevice with the following public methods:

+   - MetricValue. This method will return a decimal that represents the metric value of the most recent measurement that was captured.
+   - ImperialValue. This method will return a decimal that represents the imperial value of the most recent measurement that was captured.