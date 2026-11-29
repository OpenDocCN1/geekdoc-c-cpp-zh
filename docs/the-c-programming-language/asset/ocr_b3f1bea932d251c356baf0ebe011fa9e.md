# 28.7.3 **Unit Literals**

Thanks to the type aliases for the most common units, we can now write:

```
auto distance = Quantity<$m>{10};   // 10 meters
auto time = Quantity<$s>{20};       // 20 seconds
auto speed = distance/time;         // 5 m/s (meters per second)
```

That's not bad, but it is still verbose compared to code that conventionally simply leaves the units in the heads of the programmers:

```
auto distance = 10.0;     // 10 meters
double time = 20;         // 20 seconds
auto speed = distance/time;   // 5 m/s (meters per second)
```

We needed the `0` or the explicit `double` to ensure that the type is `double` (and get the correct result for the division).

The code generated for the two examples should be identical, and we can do better still notationally. We can introduce user-defined literals (UDLs; §19.2.6) for the `Quantity` types:

```
constexpr Quantity<$m> operator""_m(double d) { return Quantity<$m>{d}; }
constexpr Quantity<$kg> operator""_kg(double d) { return Quantity<$kg>{d}; }
constexpr Quantity<$s> operator""_s(double d) { return Quantity<$s>{d}; }
```

That gives us the literals from our original example:

```
auto distance = 10_m;    // 10 meters
auto time = 20_s;         // 20 seconds
auto speed = distance/time;   // 5 m/s (meters per second)
```

```
if (speed == 20)         // error: 20 is dimensionless
// ...
if (speed == distance)   // error: can't compare m to m/s
// ...
if (speed == 10_m/20_s)  // OK: the units match
```

I defined `+` and `/` for combinations of `Quantity`s and dimensionless values, so we can scale the units using multiplication or division. However, we could also provide more of the conventional units as user-defined literals:

```
constexpr Quantity<$m> operator""_km(double d) { return 1000*d; }
constexpr Quantity<$g> operator""_g(double d) { return d/1000; }
constexpr Quantity<$kg> operator""_mg(double d) { return d/1000000; }    // milligram
constexpr Quantity<$s> operator""_ms(double d) { return d/1000; }       // milliseconds
constexpr Quantity<$s> operator""_us(double d) { return d/1000000; }    // microseconds
constexpr Quantity<$s> operator""_ns(double d) { return d/1000000000; } // nanoseconds
// ...
```

Obviously, this could really get out of control through overuse of nonstandard suffixes (e.g., `us` is suspect even though it is widely used because `u` looks a bit like a Greek μ).

I could have provided the various magnitudes as more types (as is done for `std::ratio`; §35.3) but I thought it simpler to keep the `Unit` types simple and focused on doing their primary task well.