8191 to allow the direction of rotation to be correct in the graphics display. If a panning map is in progress, updates are suspended due to mapping being true.

```
Repeat
if mapping == false ' If not mapping
XB.Delay (250)
Range := Ping.Millimeters (PING_Pin) ' Read range
theta := HMS5B.theta ' Read Compass
XB.TX ("u") ' Send "update" command
XB.DEC (Range) ' Send range as decimal string
XB.CR
XB.DEC (8191-theta) ' Send theta of bearing (0-8191)
XB.CR
xb.DEC (Right_Dr) ' Send right drive
XB.CR
XB.DEC (Left_Dr) ' Send left drive
XB.CR
```

When mapping, the value of pan is looped from 1000 to 2000, the range of allowable servo values. The range is measured, and the PanOffset is calculated. The value of the "pan" has 1500 subtracted (recall that 1500 is a centered servo). The result is multiplied by 2047 (90 degrees, with 8191 being a full 360 degrees) and divided by the full range of pan. Finally, an "m" is sent followed by range and angle of the servo plus the pan offset. This repeats for each value of pan, from 1000 to 2000, in increments of 15 steps or 1.35 degrees (15 - 90 degrees/1000 steps = 1.35 degrees). Once mapping is complete, the system will wait until another "p" is received to exit pan mapping mode while sending a "c" to clear the video display. The variable "mapping" is used as a flag to prevent the SendUpdates code running in a separate cog from sending updates while mapping.

```
Pub Map | panValue
" Method turns servo from -45 to + 45 degrees from center in increments
" and gets ping range and returns m value at each increment

SERVO.Set(Right, 1500) ' Stop servos
SERVO.Set(Left, 1500)

SERVO.Set(Pan, 1000) ' Pan full right
XB.Delay(1000)

repeat pan from 1000 to 2000 step 15
SERVO.Set(Pan,panValue)
Range := Ping.Millimeters (PING_Pin) ' Get range calculated
' based on compass
' and pan

PanOffset := ((panValue-1500) * 2047/1000)
```