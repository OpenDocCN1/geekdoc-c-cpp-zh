
![](img/f49ac5502ff0e4268887508723e34748_421_0.png)

Figure 11-1 Preliminary Google sketch of HVAC green house.

device. Typically used in portable electric “iceless” coolers for RVs and cars, Peltier devices can act as both a cooling and heating device.

The Peltier device we used (Fig. 11-2) consisted of a 40-mm-square thermoelectric heat pump. The device conveniently operates on 12 volts DC and draws 5 A of current. On our test power supply running at approximately 12.3 V, we measured the hot side at 183.6°F and the cold side at 56.2°F. In order to reverse the hot and cold sides, all you need to do is reverse polarity of the applied 12 volts DC.

## The Cooling Tower

We mounted the Peltier device in a clear polycarbonate “cooling tower” with 12 V high-speed fans on both the external “waste” heat sink and the internal “supply” heat sink that would serve to heat or cool the inside of our model house. This cooling tower (Fig. 11-3) was made as a separate enclosure, allowing us to remove it from the model for maintenance or cleaning and also for access to the send and return air ducts and the center wiring channel (aka “wire chase”).

## The Air Registers

As we now had the capability to cool and warm air, we needed a way to remotely adjust the amount of air delivered to each room. This was a key concept in allowing us to experiment with balancing how much air was delivered to a given room. Though commercially available air registers used in residential construction consist of a series of adjustable louvers, we decided that a simple sliding panel would allow us to adjust the size of the entry port to the room while also making it clear to an observer exactly how much of the air vent was occluded. We fabricated brackets and used servo motors with linkages to adjust the sliding port cover as shown in Fig. 11-4.

![](img/f49ac5502ff0e4268887508723e34748_422_0.png)

Figure 11-2 12-volt “Peltier” solid-state thermoelectric heat pump.

![](img/f49ac5502ff0e4268887508723e34748_422_1.png)

Figure 11-3 Clear polycarbonate “cooling tower” with external and internal blower fans mounted.

![](img/f49ac5502ff0e4268887508723e34748_423_0.png)

Figure 11-4 Servo-controlled air register prototype.

## The Air Bypass System

One of the last things to be implemented was an air bypass system (Fig. 11-5) that would allow us to either recirculate the existing air in the house for normal operation or draw air from outside the house, pass it through all rooms, and then exhaust it out the opposite end of the house for “fresh air” mode of operation. The idea behind this feature was twofold: First, in the event that the external ambient air temperature was sufficient to cool or heat the inside of the house, engaging this bypass and activating only the blower fan would allow the house temperature to be brought to a comfortable level without expending energy operating the heat pump. This part was a key piece of making our HVAC system more “green.”

Second, in the event that the air inside the house was found to be unhealthy or dangerous (i.e., a natural gas leak or a buildup of carbon monoxide), the system could react by sounding an alarm, moving the bypass doors into “fresh air” position, moving every room air register to 100 percent open, and activating the blower fan, thereby purging unhealthy air from the entire house.

To implement this bypass system, two servo-controlled doors were added to the cooling tower that, when open, allow air to recirculate normally through the system (see Fig. 11-6).

When closed, they block the return-air plenum path to the fan while opening side vents in the cooling tower. These side vents allow external air to be drawn in to the fan from outside the cooling tower (a source outside the house), pushed through all the rooms in the house, and then exhausted via a vent flap at the opposite end of the house as shown in Fig. 11-7.

If you look closely at the CAD drawings of the house, you may notice that when the bypass doors are placed in the “fresh air” mode (i.e., the return air duct pathway is blocked), the air delivered to each of the rooms has no place to exit. To deal with this,

![](img/f49ac5502ff0e4268887508723e34748_423_1.png)

Figure 11-5 Photo of cooling tower servo-controlled “bypass” doors.

![](img/f49ac5502ff0e4268887508723e34748_424_0.png)

Figure 11-6 CAD “cutaway” drawing of cooling tower bypass doors in “recirculate” mode.

![](img/f49ac5502ff0e4268887508723e34748_425_0.png)

Figure 11-7 CAD “cutaway” drawing of cooling tower bypass doors in “fresh air” mode.

a servo-controlled exhaust vent “flap” (Fig. 11-8) was added to the end of the return air duct. When this flap is opened, the air exiting each room is vented out the opposite side of the house from the fresh air intakes on the cooling tower. Besides being used for emergency house ventilation or for cooling/heating the house with external air, the cooling tower bypass could also be activated manually, creating a healthier atmosphere by bringing more fresh air into the house or even as a way to reduce odors from cooking or smoking.

![](img/f49ac5502ff0e4268887508723e34748_425_1.png)

Figure 11-8 Servo-controlled exhaust vent flap at the end of the return air duct (in closed position).

![](img/f49ac5502ff0e4268887508723e34748_426_0.png)

Figure 11-9 CAD drawing of final design configuration.

## The Final Layout

In the final design, we settled on five rooms, each one a different size to simulate different-sized rooms in a typical house as shown in Fig. 11-9. A servo-controlled air register was created for each room and mounted in a central plenum that spanned the house from the cooling tower in front all the way to the back of the building. Beneath the “send” air plenum, we created a wire chase to allow us to run wire from each room back to a master control area.

## The Hinged Roof Panels

In addition to being able to control the amount of air delivered to each room, we needed a way to set a target temperature per room. We created hinged roof panels for each room and mounted pushbuttons that would allow an observer to alter the target temperature up or down simply by pressing one of the buttons. Above the buttons we added 2 x 16 LCD panels that would display both the current temperature and the target temperature to the observer as shown in Fig. 11-10.

Once all these mechanical components were mounted, it was time to design the electrical systems that would bring this creation to life.

![](img/f49ac5502ff0e4268887508723e34748_427_0.png)

Figure 11-10 Hinged top panels with RED/BLUE temperature control buttons and LCD displays.

## DESIGNING THE CONTROL ELECTRONICS: SCALABILITY AND REAL-WORLD CONSIDERATIONS

Though we are working with a model system, we don’t want to preclude the possibility that this design may be implemented on a larger scale, possibly even being used in an actual residential HVAC system. Since the Propeller chip has the ability to control multiple servos and to read multiple sensors, we sketched one of the first designs using a single Propeller to operate the entire system. This would require a “star” wiring design where each room would have a separate line running all the way back to a central wiring closet.

When planning an installation of technology such as this in a new home, or retrofitting an existing home for something similar, wiring requirements are a substantial issue, and the downside to a “star” design is the cost. There is both the cost of the wire itself and of the associated labor to run all the lines. Though the “star” wiring scheme was inherently expensive, it wasn’t a deal killer in and of itself.

However, the second strike against this design had to do with the length of the cable runs from each room back to the wiring closet. Typically, the distance between a Propeller chip and devices such as the 5 V transistor-transistor logic (TTL)-level serial LCD unit or pulse width modulation (PWM)-controlled servo motors would be on the order of a few inches to maybe a couple of feet. At real-world distances of 50 ft or
