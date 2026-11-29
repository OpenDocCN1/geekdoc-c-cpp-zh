Figure 15-9 shows an example of using a message queue when determining the speed of a rotating wheel.

![](bbox=[0.106, 0.23, 0.893, 0.53])

+   F15-9(1) The goal is to measure the RPM of a rotating wheel.

+   F15-9(2) A sensor is used to detect the passage of a hole in the wheel. In fact, to receive additional resolution, the wheel could contain multiple holes that are equally spaced.

+   F15-9(3) A 32-bit input capture register is used to capture the value of a free-running counter when the hole is detected.

+   F15-9(4) An interrupt is generated when the hole is detected. The ISR reads the current count of the input capture register and subtracts the value of the previous capture to receive the time it took for one rotation (assuming only a single hole).

```
Delta Counts    = Current Counts – Previous Counts;
Previous Counts = Current Counts;
```