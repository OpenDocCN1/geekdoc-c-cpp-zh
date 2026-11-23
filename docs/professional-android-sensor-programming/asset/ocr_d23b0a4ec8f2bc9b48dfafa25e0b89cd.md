The first if block of the method is executed when the user wants to mark the current altitude. Marking the current altitude is as simple as assigning `lastGpsAltitude` the value of `currentGpsAltitude` for the GPS-based altitude and `lastBarometerValue` the value of `currentBarometerValue` for the barometer data. Both `currentGpsAltitude` and `currentBarometerValue` are constantly updated when new calls are made to `onLocationChanged()` and `onSensorEvent()`, respectively. This means that both values always maintain the current values for their respective sensors.

The else block is executed when the user presses the toggle button after the app has marked the starting altitude. Because `DetermineAltitudeActivity` maintains the current GPS and barometer values as part of its member data, computing relative altitude is as simple as computing the difference between the current and starting altitudes for both GPS and barometer data.

In a similar fashion to `onSensorEvent()`, `onToggleClick()` computes the altitude using both the standard pressure constant and the MSLP if it has been populated. Once all the calculations are made, the UI is updated with the values to inform the user.

Figure 9-2 shows a screen capture of `DetermineAltitudeActivity` after the user has marked the current altitude, walked up a flight of stairs, and computed the relative altitude. Figure 9-3 also shows a screen capture of `DetermineAltitudeActivity`, but this time the relative altitude was calculated as the user walked down that same flight of stairs.

![](bbox=[0.085, 0.525, 0.365, 0.905])

![](bbox=[0.565, 0.525, 0.865, 0.905])

FIGURE 9-2: Increasing relative altitude

FIGURE 9-3: Decreasing relative altitude