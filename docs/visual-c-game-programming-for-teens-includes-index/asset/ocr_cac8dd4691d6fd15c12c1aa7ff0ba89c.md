# CHAPTER 3

![](bbox=[0.586, 0.115, 0.902, 0.372])

# SPRITES AND REAL-TIME ANIMATION

This chapter will show how to create a sprite using the code developed in the previous chapter for working with bitmaps. We have a lot of ground to cover here, and we’ll be going through it thoroughly because this is the foundation of the Dungeon Crawler game. You will finish this chapter with a solid grasp of sprite programming knowledge, with the ability to load a sprite sheet and draw a sprite with timed animation. Because we want a sprite to draw transparently over any background image in a game, we’ll also learn how to work with an alpha channel in a bitmap image to render an image with transparency. This chapter moves along at a pretty good clip, so you don’t want to skip ahead or you might miss some important detail.

Here’s what we’ll cover in this chapter:

+   - What is a sprite?
+   - Sprite animation theory
+   - Creating a `Sprite` class
+   - Improving the `Game` class
+   - Adding a real-time game loop
+   - Gameplay functions