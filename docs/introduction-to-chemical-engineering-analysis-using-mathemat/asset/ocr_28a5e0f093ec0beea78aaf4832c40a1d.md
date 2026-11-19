the vessel there will develop another resistance between the surface and the bulk atmosphere that we will call $h_o$, or the external heat transfer coefficient. There is an analogy to this in electrical engineering, which is three resistances in series that ultimately can be described as one cumulative resistance. Based on that analogy, the overall heat transfer coefficient, U, will be comprised as follows:

$$\frac{1}{U} = \frac{1}{h_i} + \frac{L}{\lambda} + \frac{1}{h_o}$$

Let's assume the vessel is made of a 0.25 in glass (borosilicate). On the inside we have the water and acid solution that is being agitated by a mixer. On the outside, we will assume the vessel is not jacketed and is standing in air that is not flowing. These conditions are important to specify. We will be conservative in our estimates of heat transfer coefficient, and a lower rate of heat transfer in an abundance of caution. Consulting the handbooks, or on-line sources, we find that $h_i$ can be about 1000 joules/m$^2$/°C, which is good, but the thermal conductivity of the glass wall is only 1.14 joule/sec/m$^2$/°C and the outer film heat transfer coefficient corresponds to stagnant air and so it may be as low as 5 joules/m$^2$/°C. This makes the overall heat transfer coefficient relatively small:

$$\frac{1}{U} = \frac{1}{1000} + \frac{0.25 * \frac{1}{39.4}}{1.14} + \frac{1}{5} = 0.2065 \frac{m^2 * ^\circ C}{joule} = 4.85$$ $$\Rightarrow U \simeq 5 \frac{joule}{m^2 * ^\circ C * sec}$$

We could increase this external heat transfer coefficient, if we assumed that air would be forced over the walls of the reactor. A water jacket would act as an effective heat exchanger and would take heat away even more efficiently, but we will use this worst case scenario because that is how we have pictured the system.

Now we can compute the rate of heat dissipation for a given temperature difference between the inside of the vessel and the surroundings, and from that rate, assuming it remains fixed, we can compute the approximate time required to dissipate all the heat that this reaction will generate. We will assume that the temperature differential will be fixed at 30°C, and the surroundings will be at 25°C; the interior of the reactor will be at about 55°C. The area of the walls of the vessel area:

$$A_w = C \times H = \pi \times d \times H = 3.14 \times 5 \times 10 = 157 \text{ ft}^2$$

We will also assume that the floor of the reactor also transfers heat through its area in the same way as does the wall.

$$A_f = \frac{\pi d^2}{4} = \frac{\pi * 5^2}{4} = 19 \text{ ft}^2$$