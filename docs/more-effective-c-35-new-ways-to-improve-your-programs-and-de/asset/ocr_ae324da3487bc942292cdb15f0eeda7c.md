of an `Array1D` object in the two-dimensional array example we saw at the beginning of this Item, and there isn’t much chance that an `ArraySize` object (see Item 5) would be passed to a function expecting a different type. In many cases, proxies can stand in for real objects perfectly acceptably. When they can, it is often the case that nothing else will do.

# Item 31: Making functions virtual with respect to more than one object.

Sometimes, to borrow a phrase from Jacqueline Susann, once is not enough. Suppose, for example, you’re buckling for one of those high- profile, high-prestige, high-paying programming jobs at that famous software company in Redmond, Washington — by which of course I mean Nintendo. To bring yourself to the attention of Nintendo’s management, you might decide to write a video game. Such a game might take place in outer space and involve space ships, space stations, and asteroids.

As the ships, stations, and asteroids whiz around in your artificial world, they naturally run the risk of colliding with one another. Let’s assume the rules for such collisions are as follows:

+   - If a ship and a station collide at low velocity, the ship docks at the station. Otherwise the ship and the station sustain damage that’s proportional to the speed at which they collide.
+   - If a ship and a ship or a station and a station collide, both participants in the collision sustain damage that’s proportional to the speed at which they hit.
+   - If a small asteroid collides with a ship or a station, the asteroid is destroyed. If it’s a big asteroid, the ship or the station is destroyed.
+   - If an asteroid collides with another asteroid, both break into pieces and scatter little baby asteroids in all directions.

This may sound like a dull game, but it suffices for our purpose here, which is to consider how to structure the C++ code that handles collisions between objects.

We begin by noting that ships, stations, and asteroids share some common features. If nothing else, they’re all in motion, so they all have a velocity that describes motion. Given this commonality, it is natural to define a base class from which they all inherit. In practice, such a class is almost invariably an abstract base class, and, if you heed the