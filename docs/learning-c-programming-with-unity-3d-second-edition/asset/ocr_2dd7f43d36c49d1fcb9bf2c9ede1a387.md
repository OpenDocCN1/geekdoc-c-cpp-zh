![](bbox=[0.26, 0.08, 0.75, 0.35])

Continuing with the Unity-SampleGame, open the Section 4.10 scene to review what's going on.
The process begins with needing to fire projectiles from the character. Projectiles will originate from
the Robo character, so the script should start there.
Following the logic we'll want a way to determine how and when the projectiles should be created.
Weapons in games often have a rate of fire, or how many projectiles are created per minute.

```
// convert RPM to tenthsOfSeconds
float NextShot(float rpm)
{
    // 600 rounds per minute
    // +/- 60 minute
    //________
    //= 10 rounds per second
    float perSecond = rpm / 60;

    // tents of a second
    // between each round
    //
    // 1 second
    // +/- 10 rounds per second
    //=0.1 seconds

    float tenths = 1 / perSecond;
    return tenths;
}
```

To use this in Unity we need to convert rounds per minute into tenths of seconds. The conversion in the
example takes a supposed 600 rpm and converts that into 0.1f seconds with some basic math.