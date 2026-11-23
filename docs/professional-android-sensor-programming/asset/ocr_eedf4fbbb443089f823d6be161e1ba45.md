![](bbox=[0.1, 0.09, 0.65, 0.37])

FIGURE 8-2: Accelerometer data of a device lying in its back

To remove the effect of gravity on the acceleration values, a high-pass filter can be applied to the raw accelerometer data. A high-pass filter will reduce the offset that is caused by the constant force of gravity being applied to the device. When using the accelerometer data, this is probably a necessity for an app because including gravity can lead to erroneous calculations. Figure 8-3 shows a plot of accelerometer data where a high-pass filter has been applied to the raw data. Notice that with the high-pass filter applied, all axes values are ≈ 0 while the device is lying motionless.

Chapter 6 dives much deeper into the details of filtering sensor data.

![](bbox=[0.1, 0.63, 0.65, 0.91])

FIGURE 8-3: Accelerometer plot with a high-pass filter applied