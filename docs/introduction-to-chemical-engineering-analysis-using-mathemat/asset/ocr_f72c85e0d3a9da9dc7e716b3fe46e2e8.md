```
Clear["Global`* "]
Solve[{
{0 == ((1 - Φa)/θ - kad Φa,{Φa}]
{{
    {Φa -> 1/(1 + kadθ) }}
}}
```

Solving both equations simultaneously to find Φd:

```
Clear["Global`* "]
Solve[{
{0 == (1 - Φa)/θ - kad Φa,
0 == - Φd/θ + kad Φa},
{Φa,Φd}]
{{
    {Φa -> -1/(θ(-kad) - 1), Φd -> θkad/(θkad + 1) }}
}}
```

The concentration of A leaving the reactor is the product of the first order rate constant and the holding time over the sum of one plus the product of the first order rate constant and the holding time. The first order rate constant, we recall, has dimensions of reciprocal time, and the holding time is just time, so their product is dimensionless. In fact this product, kad θ, is actually the ratio of the holding time to the characteristic time required for the chemistry to occur. If the rate constant is taken to be of order unity, then let's see how the concentrations of A and D change with holding time.

```
Φa[θ_] := 1/(1 + kadθ)
Φd[θ_] := kadθ/(1 + kadθ)
kad = 1;
Plot[{Φa[θ], Φd[θ]}, {θ, 0, 50},
PlotStyle -> {Hue[0], Hue[.6]},
```