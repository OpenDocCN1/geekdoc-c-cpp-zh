# FIGURE 10.5 Data Areas of main and scan_planet During Execution of status = scan_planet (&current_planet);

![](bbox=[0.26, 0.11, 0.9, 0.46])

In the next section, we see how to write a function that fills up a planet_t structure with input data and returns this structure as the function value. This alternative way of approaching input of structures avoids the need for indirect referencing, but it cannot return a status indicator as the function value in the same way scan_planet does.

# TABLE 10.2 Step-by-Step Analysis of Reference &(*plnp).diameter

| Reference | Type | Value |
| :--- | :--- | :--- |
| plnp | planet_t * | address of structure that main refers to as current_planet |
| *plnp | planet_t | structure that main refers to as current_planet |
| (*plnp).diameter | double | 12713.5 |
| &(*plnp).diameter | double * | address of colored component of structure that main refers to as current_planet |