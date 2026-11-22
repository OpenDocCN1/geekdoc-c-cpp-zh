First, check that you're not out of ammunition 6. If you're not, print "BOOM!" Then, decrement the self.ammo attribute by the number of guns (self.guns) 5 and display the number of rounds left. Otherwise, print a message that you're out of ammunition.

One thing to note here is that the methods we've defined are not returning anything. Instead, they're changing attribute values in place. This behavior is very similar to the ill-advised technique of altering global variables within functions (see Chapter 12). What makes these methods acceptable, however, is that the attributes exist under the class umbrella rather than in the global namespace. Because changes are confined to the local namespace of the class, it's easier to track and debug issues than if you used global variables.

# Instantiating Objects and Calling Instance Methods

We've defined a Fragate class and some methods for working with a Frigate object. Now, let's instantiate a ship and start using it. Add the following code, unindented, to ships.py and save the file:

```
garcia = Frigate('garcia')
print(f"**n-------------------{Frigate.designation} {garcia.name.upper()}-------------------")
print(f"**nCrew complement = {garcia.crew()}")
garcia.fire_guns()
garcia.fire_guns()
garcia.helm(heading=180, speed=30)
```

This code first instantiates a new Frigate object named "Garcia" and assigns it to the garcia variable. It then prints the name of the ship, calling the built-in upper() method to print in uppercase characters.

Note that this code prints the "USS" designation by accessing the designation class attribute using the class name (Frigate.designation). You might have noticed that it would be easier to type "USS" here rather than access the designation attribute. We're using this attribute to demonstrate how class attributes work, but also to highlight a common problem with class attributes: in many cases, you can find an equally good alternative to avoid using them.

Next, the code prints the crew complement, using dot notation to access the crew attribute. Finally, it fires the guns twice and then changes the ship's direction and speed.

If you run the file, you should get this output:

```
---------USS GARCIA---------
Crew complement = 200
BOOM!
garcia ammo remaining = 598 shells
BOOM!
```