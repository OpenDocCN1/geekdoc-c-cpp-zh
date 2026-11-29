# **CHAPTER 4**

![](bbox=[0.595, 0.115, 0.895, 0.385])

# # COLLISION DETECTION

Thanks to the code developed over the last two chapters, we can draw and animate sprites on the screen. In this chapter, we will make them more lifelike by giving them the ability to bump into each other. This is done using a technique called *collision detection*. A collision occurs when two sprites touch or overlap each other. To demonstrate this new concept, we will create a simple project called Archery Game. Collision is a higher-level technique than previous topics you have learned so far, which have focused more on just getting something up on the screen. This is a very direct way to test for collisions. Another technique, which is ultimately used in Dungeon Crawler, is to calculate the distance between two sprites. Let's start with the simpler of the two in this chapter, and the distance approach down the road in the gameplay chapters.

Here's what we'll cover in this chapter:

+   - Reacting to solid objects
+   - Rectangle intersection
+   - Collision test
+   - Archery Game (Collision demo)

# ## REACTING TO SOLID OBJECTS

Collision detection is an important technique that you should learn. It is a requirement for every game ever made. I can't think of any game that does not