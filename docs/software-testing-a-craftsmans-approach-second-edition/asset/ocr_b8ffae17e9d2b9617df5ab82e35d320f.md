![](bbox=[0.13, 0.07, 0.76, 0.5])

Figure 15.11 EDPN for the windshield wiper system.

outputs of the associated transitions. This seems a little artificial, but it makes the markings work smoothly.

We can execute the EDPN in Figure 15.11, but we need to devise (or rationalize) an initial marking. Notice that none of the places is an external input. This means we must arbitrarily determine some starting position for the dial and lever. The physical reality is that both devices can be in exactly one position at a time (a form of contraries), thus, exactly one of d1, d2, d3, and d4 is always marked; similarly for d5, d6, and d7. We will assume that the car is shipped with the lever in the off position and the dial at position 1. Table 15.5 shows the marking sequence for the following scenario:

| User Input | Expected Output |
| :--- | :--- |
| Lever up one position | 6 strokes per minute |
| Lever up one position | 30 strokes per minute |
| Dial up one position | 30 strokes per minute |
| Lever down one position | 12 strokes per minute |
| Lever down one position | 0 strokes per minute |