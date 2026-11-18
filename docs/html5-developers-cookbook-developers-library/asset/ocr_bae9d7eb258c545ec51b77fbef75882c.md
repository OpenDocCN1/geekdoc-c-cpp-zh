# Submit a calculation

![](bbox=[0.31, 0.15, 0.43, 0.25])

Figure 13.4 Output for submitting a calculation while online

# Listing 13.4 Manifest for the Calculation App

```
```
CACHE MANIFEST
# Version 1.0

CACHE:
13_3_calculation.js
13_3_offline_style.css

NETWORK:
13_3_offline_style2.css

FALLBACK:
connection-tick.gif connection-cross.gif
13_3_offline_contact.html 13_3_offline_offline.html
```
```

If you try this example while online, you will see the pretty Comic Sans font and the check mark graphic (see Figure 13.4), but if you then go offline and refresh, the app has no font assigned, and the X graphic is showing (see Figure 13.5). If you complete the calculation and attempt to access the contact form, you will instead see the “Ring us” page shown in Figure 13.6.

# Submit a calculation

![](bbox=[0.31, 0.76, 0.43, 0.87])

Figure 13.5 Output for submitting a calculation while offline