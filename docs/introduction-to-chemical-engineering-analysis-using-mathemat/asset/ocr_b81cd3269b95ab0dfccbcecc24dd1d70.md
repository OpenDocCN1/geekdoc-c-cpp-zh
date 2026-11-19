Cistot = the total number of molecules of i that could be adsorbed if all were adsorbed in a close-packed monolayer using all the area

Kadks = the adsorption equilibrium constant, which is the ratio ka/kd.

Dividing through by the total number of sites provides the fraction of sites that are occupied at equilibrium, and we call this θ in the Langmuir isotherm.

Kads = \frac{(Cise/Cistot)}{Cige(Cistot - Cise)/Cistot}

Kads = \frac{θ}{Cige(1 - θ)}

```
Solve [ Kads== θ / Cige(1 - θ), θ ]
```

{ { θ -> CigeCads / 1 + CigeCads } }

If we measure the rate of adsorption at early time in an experiment, paying close attention to the mass flow rate into the system so that it balanced the rate of adsorption, then we can compute ka from the flow and the physical parameters, the bed, and the vessel:

ka ρg C_is,tot ≈ \frac{(ρf - ρg) q}{(1 - ε) As ρs V}

and

ka ≈ \frac{(ρf - ρg) q}{(1 - ε) As ρs V} \left( \frac{1}{ρg C_is,tot} \right)

Because, as we see below, in that time frame, the gas phase concentration (density) changes very little.

```
tmax = 5000
b1b = Plot[ρ[g][r], {t, 0, tmax}],
AxesLabel ->
{"t (s)", "conc in the gas phase (g/cm^3)"},
```