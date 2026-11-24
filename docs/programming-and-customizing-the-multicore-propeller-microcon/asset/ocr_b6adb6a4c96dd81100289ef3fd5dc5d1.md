# CON

```
_clkmode = xtal1 + pll16x       ' Crystal and PLL settings
_xinfreq = 5_000_000             ' 5 MHz x 16 = 80 MHz
```

# OBJ

```
vp     : "terminal"            ' ViewPort conduit object
time   : "Timestamp Object"      ' TimeStamp object
```

# VAR

```
long vptx, vprx
long minutes, seconds, milliseconds, count
```

# PUB Go

```
' Configure ViewPort for Terminal communication, variable display,
' and share vptx through count.
vp.config(String("start:terminal::terminal:1"))
vp.config(String("var:vptx,vprx,minutes,seconds,milliseconds,count"))
vp.share(@vptx,&count)
waitcnt(cnt+clkfreq)
vp.clear
```

```
time.Start(10, 59, 999)       ' Start timestamp cog
```

```
repeat                       ' Main loop
  if vp.rxcheck <> -1        ' If key in buffer
    vp.RxFlush               ' Clear buffer
    time.GetTime(@minutes)   ' Get a timestamp
    vp.Dec(Count)            ' Count to Terminal
    if count++ == 10         ' Call alarm when count=10
      Alarm
```

# PUB Alarm

```
vp.Str(String("Alarm!"))     ' Display alarm string in Terminal
count~                       ' Clear count variable
```

The Test Timestamp... object makes it possible to effectively utilize ViewPort's debugging features, including terminal, stepping, and variable modification, shown in Fig. 3-23.

To debug the Test Timestamp Object with ViewPort Events.spin object, follow these steps:

+   ✓ Copy Test Timestamp Object with ViewPort Events.spin to C:\Program Files\ViewPort...\mycode.