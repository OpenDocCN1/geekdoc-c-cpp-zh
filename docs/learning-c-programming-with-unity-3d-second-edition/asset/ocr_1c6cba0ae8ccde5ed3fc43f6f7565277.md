# 5.6.4 Physics Settings

![](bbox=[0.312, 0.125, 0.686, 0.353])

To keep things all in check on the physics, the colliders that are on both the Bad Guys and the Player are set to the Target tag. The projectiles are set to the Projectile tag. Tags allow a filter to enable the physics certain leeway to enable specific objects to pass through some colliders and hit others. In the grid above the Projectile/Target box is checked. This means that the projectiles can only contact a target. The Target/Target checkbox is also checked to prevent the characters from passing through one another.

![](bbox=[0.246, 0.508, 0.752, 0.831])

The start point is placed away from the character. This is to ensure that the projectile doesn't contact the BadGuy or the Player as the projectile is instantiated. The z axis (the blue arrow) indicates the forward direction of the starting point.