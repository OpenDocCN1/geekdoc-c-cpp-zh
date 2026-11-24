# Master Board Cog: Calculate Optimum Values

Calculate Average actual temperature Average requested temperature

Calculate Vent positions for all rooms

Calculate Heat/Cool/OFF recirculate or fresh air

Compensate for back pressure

Pause for X ms

All calculated data is stored in global variables that can be seen across cogs. This is accomplished by sending memory pointers for each of the variables to the main object to the cog. The cog updates these values where they can be used by other cogs.

The first experimental algorithm for calculating the vent positions is: (! (TargetTemp - CurrentTemp)*10 if value > 100 then value = 100.

To compensate for back pressure the experimental method is: If sum(all rooms vents) < 100% then divide deficit/total rooms assign additional value to all rooms.

# Figure 11-21 Master board cog flow chart.

```
' Calculate Room averages
OverallAverageTemp10X:=0
OverallAverageDesiredTemp10X:=0
repeat count from 0 to 4
  OverallAverageTemp10X:= OverallAverageTemp10X +
  LONG[RoomCurrentTemp10X+(count*4)] <-
  OverallAverageDesiredTemp10X:=OverallAverageDesiredTemp10X +
  LONG[RoomTargetTemp10X+(count*4)] <-

OverallAverageTemp10X:= OverallAverageTemp10X/5
OverallAverageDesiredTemp10X:= OverallAverageDesiredTemp10X/5
```

Vent positions are then calculated for each room based on its 'need' according to its temperature reading. Again, the Spin code to accomplish this is straightforward: