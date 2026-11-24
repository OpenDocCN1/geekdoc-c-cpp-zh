front of the airplane divided by the total weight. A weight times its distance from the front of the plane is called a moment arm or simply a moment.

Distance from the front of the plane? We need to know where each passenger is sitting, where the closet is, and where the baggage is stored. We go back to the Starship-1 manual and find the following table:

| Loading Station | Distance from Nose (inches) |
|---|---|
| Crew seats | 143 |
| Row 1 seats (2) | 219 |
| Row 2 seats (2) | 265 |
| Row 3 seats (2) | 295 |
| Row 4 seats (2) | 341 |
| Closet | 182 |
| Baggage | 386 |

![](bbox=[0.185, 0.495, 0.785, 0.635])

The manual also tells us that the aircraft has several fuel tanks, which are found in different places in the plane. As fuel is added, it automatically flows into different tanks so that the center of gravity changes as the tanks are filled. There are four formulas for computing the distance from the nose to the "center" of the fuel tanks, depending on how much fuel is being loaded into the plane. The following table lists these distance formulas:

| Gallons of Fuel (G) | Distance Formula (D) |
|---|---|
| 0–59 | D = 314.6 × G |
| 60–360 | D = 305.8 + [–0.01233 × (G – 60)] |
| 361–520 | D = 303.0 + [0.12500 × (G – 361)] |
| 521–565 | D = 323.0 + [–0.04444 × (G – 521)] |