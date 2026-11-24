![](bbox=[0.14, 0.1, 0.55, 0.28])

# Figure 4-26 Memisc 2125 Accelerometer test schematic.

convert the clock tick pulse measurements into microsecond pulse measurements before storing them in the ax and ay variables.

```
" Test MXD2125 Simple Object

CON
  _clkmode = xtall + pll16x       ' Crystal and PLL settings.
  _xinfreq = 5_000_000            ' 5 MHz crystal x 16 = 80 MHz

OBJ
  accel  : "MXD2125 Simple"       ' Memisc 2125 object
  pst    : "Parallax Serial Terminal" ' Serial communication object

PUB go | ax, ay, us
  accel.Start(26, 27)             ' x-axis to P26, y-axis to P27
  pst.Start(115200)               ' Start Parallax Serial Terminal

  us := clkfreq/1_000_000         ' Clock ticks in a microsecond

  repeat
    ' Get microsecond measurements for the x and y axes.
    ax := accel.x / us
    ay := accel.y / us

    ' Display measurement at 10 Hz
    pst.Str(String(pst#CE, pst#HM, "ax = "))
    pst.Dec(ax)
    pst.Str(String(pst#CE, pst#NL, "ay = "))
    pst.Dec(ay)
    waitcnt(clkfreq/10 + cnt)
```