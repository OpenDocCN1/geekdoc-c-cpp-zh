and

$$(\rho_f - \rho_g)q = (1 - \epsilon) \text{rate}_{ads,net} A_s \rho_s V$$$$(\rho_f - \rho_g)q = (1 - \epsilon) A_s \rho_s V [ k_a \rho_g (C_{s,tot} - C_s) - k_d C_s ]$$$$\frac{(\rho_f - \rho_g)q}{(1 - \epsilon) A_s \rho_s V} = [ k_a \rho_g (C_{s,tot} - C_s) - k_d C_s ]$$

This equation results, if the gas phase concentration does not change. This means that the rate at which mass flows into the unit is exactly balanced by the rate of adsorption. That very nice result can now be used to replace the explicit rate of adsorption on the right side of the mass balance for the adsorbed gas:

$$\frac{dC_s(1-\epsilon)A_s\rho_sV}{dt} = (\rho_f - \rho_g)q$$

We can check this for unit consistency:

$$\frac{dC_s}{dt} = \frac{(\rho_f - \rho_g)q}{(1-\epsilon)A_s\rho_sV} \equiv \left(\frac{g}{\text{cm}^3}\right) \left(\frac{\text{cm}^3}{\text{sec}}\right) \left(\frac{\text{cm}^2}{\text{g}}\right) \left(\frac{1}{\text{cm}^3}\right) \equiv \frac{g}{\text{cm}^2\text{sec}}$$

Given that the gas phase concentration is constant, the concentration on the surface of the adsorbent is immediately integrated to a linear form in time:

$$C_s[t] = \frac{(\rho_f - \rho_g)q}{(1-\epsilon)A_s\rho_sV} t = \text{Constant} * t$$

So, we have a system that is in a pseudo-steady state, so called because the gas phase pressure remains constant, even as the concentration on the surface of the adsorbent is linearly increasing in time. We also notice that there is no mathematical limit to the mass that can be adsorbed on the surface. To cut this solution off we need additional information.

Using the same parameters as we used earlier and with the addition of the density of the delivery stream and the volumetric flow rate of that stream, we can compute the time that would be required to load the adsorbent to capacity. This will be the ratio of the total mass capacity of the adsorbent given as $(C_{stot}(1-\epsilon)\rho sAsV)$ to the mass delivery rate, which is the product of the density of the gas and the flow rate $((\rho_f - \rho_g)q)$ with a conversion factor from seconds to hours:

```
q = 10000(* cm^3/sec *);
C_stot = 1. * 10^-8(* g/cm^3 *);
```