```
Miranda show red_light
*
0
0

Miranda show green_light
0
0
*

Miranda show redamber_light
*
*
0
```

In order for show to work in the above manner, it is necessary to define an extra interface function called showtraffic_lights:

```
abstype traffic_lights
with
start_light        :: traffic_lights
next_light         :: traffic_lights -> traffic_lights
showtraffic_lights :: traffic_lights -> [char]

lights ::= Green | Red | Amber | RedAmber

traffic_lights == lights

start_light = Green

next_light Green  = Amber
next_light Amber  = Red
next_light Red    = RedAmber
next_light RedAmber = Green

showtraffic_lights Green  = "\0\n 0\0*\n"
showtraffic_lights Red    = "*\n 0\0\0\n"
showtraffic_lights Amber  = "\0\0\0\0\n"
showtraffic_lights RedAmber = "*\n *\0\0\n"
```

In the above example, the special-purpose “show” interface function takes one argument (of type traffic_lights) and returns a value of type [char].