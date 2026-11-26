![](bbox=[0.19, 0.17, 0.77, 0.65])

Figure 5.1. The top image is from a realistic landscape scene rendered using the Unreal Engine. The bottom image is from the game *Firewatch* by Campo Santo, which was designed with a illustrative art style. (Upper image courtesy of Gökhan Karadayı, lower image courtesy of Campo Santo.)

Like most shading models, this example is affected by the surface orientation relative to the view and lighting directions. For shading purposes, these directions are commonly expressed as normalized (unit-length) vectors, as illustrated in Figure 5.3.

Now that we have defined all the inputs to our shading model, we can look at the mathematical definition of the model itself:

\(c_{shaded} = s\ c_{highlight} + (1 - s)\ (t\ c_{warm} + (1 - t)\ c_{cool}). \quad (5.1)\)