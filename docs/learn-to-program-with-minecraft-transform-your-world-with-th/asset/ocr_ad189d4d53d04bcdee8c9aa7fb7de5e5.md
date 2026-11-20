the y-axis, all you have to do is change your code and set up to 2. You can see the effect of all three versions (Listings 3-1 and 3-2, 3-6, and 3-7) of the program in Figure 3-4.

![](bbox=[0.24, 0.13, 0.91, 0.4])

Figure 3-4: The three versions of the program have the same effect, even though they are different.

# MISSION #8: SPEED BUILDING

Usually, you spend your first day in Minecraft building a shelter. With what you've learned so far, you can build a simple house and spend your first night in style! The program in this mission will help you quickly generate a building's walls, ceiling, and floor. Instead of spending lots of time placing every block by hand, you can construct the basic structure of your building in a few lines of code.

You've used setBlock() to create a single block, but setBlocks() has a friend called setBlocks(), which creates several blocks in the shape of a cuboid. A cuboid is a 3D rectangle. A cuboid's length, width, and height can all be different values.

The setBlocks() function lets you create many blocks in a large area. To use setBlocks(), just pass it two sets of coordinates and the block type. The first set of coordinates identifies where you want one corner of the cuboid, and the second set specifies where you want the opposite corner. Figure 3-5 shows the corners of the cuboid, labeled with their coordinates.

![](bbox=[0.6, 0.69, 0.88, 0.86])

Figure 3-5: A cuboid and the coordinates used to set its dimensions

Let's create the cuboid in Figure 3-5. As you can see in Listing 3-8,