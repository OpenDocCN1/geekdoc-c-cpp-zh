A builder chooses from many premade objects to construct a bike in very little time. Can you imagine having to create every object yourself? Utilizing a set of high-quality objects saves you an immense amount of time.

![](bbox=[0.1, 0.09, 0.75, 0.44])

# **Figure 2-18** Building block objects used in a bike application.

```
VAR
long Cog
long Stack[32]
'Holds ID of started cog
'Stack workspace for cog
```

```
PUB Start(Pin, Duration, Count)
{(Start flashing led on Pin, for Duration, a total of Count times.)}
Stop
Cog := cognew(LED_Flash(Pin, Duration, Count), @Stack) + 1
```

```
PUB Stop
{(Stop flashing led.)}
if Cog
cogstop(Cog - 1)
'Did we start a cog?
' If so, stop it
```

```
PRI LED_Flash(Pin, Duration, Count)
{(Flash led on PIN for Duration a total of Count times.
Duration is in 1/100th second units.)}
Duration := clkfreq / 100 * Duration 'Calculate cycle duration
dira[16..23]~~ 'Set pins to output
```