![](bbox=[0.176, 0.092, 0.826, 0.302])

Figure 3.34: The Attenuation Radius of a Point Light

# Light Mobility

With the point light selected, notice in the Transform section of the Details panel that there is a Mobility property. This property can be one of three different options:

+   - Static : Static lights cannot move or change in the game.
+   - Stationary : Stationary lights cannot move in the game. They can change their intensity and color in the game, however.
+   - Movable : Movable lights can have their position, color, and intensity change in the game. This is the most computationally expensive setting for a light's mobility and should be used sparingly.

If a light doesn't need to be changed in game, setting its Mobility to Static will optimize performance. Light bulbs in the ceiling of a room in a building are typical candidates for a static point light. A candle sitting on a table may pulse and fade in intensity and thus a stationary light would be appropriate, because it doesn't need to move but it needs to change its intensity. A flashlight carried by a Character will require a movable light because it is being carried around in the level and it will be expected by the player that the light will dynamically cast shadows as it hits various items in the world.

As we have seen, we can change properties to customize the light source. Point lights are good for adding light to an area in your scene,