+   - The component is protected from user meddling (like me trying to rewire a heater).
+   - Things are less complex because the interdependencies between modules have been reduced as much as possible.

This is the way that modules, or objects, should work in an object-oriented program. You want the objects to limit their knowledge of other objects to what those objects can do — like turning on and off. That way, if you change something, you don't have to go digging through a zillion lines of code to figure out whether any code in your program is depending on something being done in a particular way and then changing that dependent code to work with the new way it will be done. Ignorance is bliss — for the programmer, that is.

# Polymorphism

After my device worked so well for me, my wife decided she wanted one, too. The problem is she had a different kind of car with a different heater control, and my old component interface wouldn't work. Well, this time I did have to make some changes, but all I had to do was change the component interface to the heater. I kept the uPhone interface the same, which also meant no changes to the uPhone, as shown in Figure 3-3.

![](bbox=[0.078, 0.565, 0.842, 0.863])

What you are looking for is a situation in which the requestor doesn't even care who receives the message, as long as it can get what it wants.