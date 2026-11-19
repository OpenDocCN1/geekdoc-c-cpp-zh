$X_{ij}^g = x_{ij}g$
$X_{ui}^g = x_{vi}g$
$X_{uj}^g = x_{vj}g$

For this case, we will let the adsorption be highly favorable with ka/kd = 10^6 cm^3/g and with ka = 10 cm^3/g*sec, and kd = 10^-5 sec^-1. We will use the same molecular weight, 16 g/mole, as in the earlier example, temperature will be set to 300K. The pressure in the supply stream will be 1.1 atmospheres. The mole fraction of the non-adsorbing gas, i, will be 0.9 and the balance will be the adsorbate, j. The flow rates in and out of the unit will be set to 1500 cm^3 per second, which is about 130 m^3 per day, giving the unit a holding time of about 24 minutes. The other parameters are the same as we have used in the other models.

```
Clear[ka, kd, Pfig, rhoG, rhoG, rhoG0, co, epsilon, V,
rhoS, As]
ka = 10*( cm^3 / g sec *);
kd = 10^-5 (* sec^-1 *);
Mw = 16;
T = 300(* K *);
R = 82.05(* cm^3 atm / mole K *);
Pfig = 1.1 (* atm *);
rhoG = 9Pfig / (R*T*Mw) * (k / cm^3 *)
rhoFig = 1*Pfig / (R*T*Mw) * (k / cm^3 *)
rhoG0 = Pfig / (R*T*Mw) * (k / cm^3 *)
q = 1500(* cm^3 / sec *);
qf = 1500(* cm^3 / sec *);
epsilon = 0.4; (* unitless *)
V = 2 10^6(* cm^3 *);
rhoS = 2.(* g cm^-3 *);
```