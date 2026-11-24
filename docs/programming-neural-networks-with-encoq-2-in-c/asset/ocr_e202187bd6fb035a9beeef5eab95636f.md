```
if (thrust && this.Fuel > 0)
{
    this.Fuel--;
    this.Velocity += THRUST;
}
```

```
this.Velocity = Math.Max(
    -TERMINAL_VELOCITY, this.Velocity);
this.Velocity = Math.Min(
    TERMINAL_VELOCITY, this.Velocity);
```

```
if (this.Altitude < 0)
)
    this.Altitude = 0;
}
```

```
public String Telemetry()
{
    StringBuilder result = new StringBuilder();
    result.Append("Elapsed: ");
    result.Append(Seconds);
    result.Append(" s, Fuel: ");
    result.Append(this.Fuel);
    result.Append(" l, Velocity: ");
    result.Append(String.FormatDouble(Velocity, 4));
    result.Append(" m/s, ");
    result.Append((int)Altitude);
    result.Append(" m");
    return result.ToString();
}
```

```
public int Score()
{
    return (int)((this.Fuel * 10)
    + this.Seconds + (this.Velocity * 1000));
}
```

```
public bool Flying
{
    get
    {
        return (this.Altitude > 0);
    }
}
```