array BODYMAX is the same as the number of bodies you are simulating. Each element of the array body holds a BODYTYPE structure, which stores the position, velocity, acceleration, and mass of the body:

```
struct BODYTYPE {
    double pos[NUMDIMENSIONS];
    double vel[NUMDIMENSIONS];
    double acc[NUMDIMENSIONS];
    double mass;
    // ...
};
BODYTYPE body[BODYMAX];
```

![](bbox=[0.15, 0.29, 0.88, 0.6])

FIGURE 14-2: The Hotspot analysis shown in Amplifier XE

To perform a brute-force simulation, the interaction between every body is calculated in a triple-nested loop within the function runSerialBodies. At the innermost level of the loop, the function addAcc combines the acceleration of the two bodies. Once all the accelerations have been calculated, the function ApplyAccelerationsAndAdvanceBodies applies the new accelerations to each body in the simulation:

```
void runSerialBodies(int n)
{
    // Run the simulation over a fixed range of time steps
    for (double s = 0.; s < STEPLIMIT; s += TIMESTEP)
    {
        int i, j;

        // Compute the accelerations of the bodies
        for (i = 0; i < n - 1; ++i)
            for (j = i + 1; j < n; ++j)
                addAcc(i, j);

        // Apply new accelerations
        ApplyAccelerationsAndAdvanceBodies(n);
    }
}
```