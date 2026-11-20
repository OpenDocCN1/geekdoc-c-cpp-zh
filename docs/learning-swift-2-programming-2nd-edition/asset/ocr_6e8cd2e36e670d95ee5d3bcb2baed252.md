# 11. Making Games with Physics

SpriteKit makes it easier than ever to make physics-based games. In this chapter we will create our own physics-based game, without any extra math needed. SpriteKit will do all the physics-based animations and take care of everything needed to make a fully functional game in Swift. We are going to make a game similar to Peggle. You drop a ball and it hits other balls, and each ball it hits gets removed at the end of the ball’s journey to the bottom. This game will be the basis for any other ball-dropping game you want to make. In the process of making this simple game, you will understand how you can take this game further and make your own game. We will cover collision detection again, but this time we will go deeper. We will cover the physics engine and how you apply basic physics properties to sprites to make them do whatever you want. Let’s get started.

In this chapter we will cover a lot of material, and we will move at a little faster pace so we don’t repeat stuff we learned in other chapters. If you haven’t read the first two chapters on SpriteKit (Chapters 5 and 10), you might want to do that first.

# Making a Physics-Based Game

Making a physics-based game in SpriteKit is the same process as making a non–physics-based game. In fact, the games we have been making in SpriteKit have been physics-based games already because we have used the built-in collision detection. The only thing we haven’t taken advantage of is gravity (and, in turn, many other physics properties). To get started, let’s take a look at the game we will make (see Figure 11.1).

![](bbox=[0.07, 0.51, 0.92, 0.86])

Figure 11.1 Our physics-based game

In this game the ball falls from the top and hits other balls. When the ball gets to the bottom, the game removes all the balls you hit. If for some reason the ball gets stuck, the