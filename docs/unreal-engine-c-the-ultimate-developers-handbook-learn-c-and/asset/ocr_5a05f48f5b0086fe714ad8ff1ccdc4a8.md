There are many properties you can mess with in the **Details** panel. In the _Appearance_ section, for example, you can change the fill color and opacity. Fiddling with these features is left as a practice exercise to the reader. Also notice in the **Hierarchy** panel:

![](bbox=[0.353, 0.188, 0.646, 0.287])

Figure 9.51: The Hierarchy Panel

The **Canvas** panel can be thought of as the default Scene Component in Actor Blueprints. It acts as the parent to which other elements are attached. The progress bar we added was given a default name here, and it can be selected and renamed. The more HUD elements you add, the more you will be able to arrange them here, and attach them to one another similarly to how Components are attached to one another in Actor Blueprints.

Now that we have created Character Health and show it on the screen with a progress bar, we are ready to move on to other gameplay mechanics. Floor switches and doors are present in many action games and make the world more interactive. We will dive into these next.

# Floor Switches and Doors

A floor switch is a block that the Character can step up onto and trigger the opening of a door, the raising of a platform, or some other action in the game. These are common in action games, and we can easily implement this functionality using the overlap capabilities we have learned. We will also learn how to raise a door in a smooth manner according to a **Timeline** – a special tool for determining how a value changes over time.

# Creating the FloorSwitch Class