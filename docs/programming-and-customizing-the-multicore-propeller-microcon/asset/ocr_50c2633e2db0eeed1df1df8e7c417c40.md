# TRADITIONAL MICROCONTROLLER APPROACH

For some perspective, let's look at how your traditional low-power/cheap microcontroller would implement this fantastical game. The majority of the time is spent drawing the image on the TV screen. The vertical sync is typical when anything other than video in a game (sampling the gamepad, sound, game logic, networking, etc.) is dealt with. If you are unfamiliar with game programming, the vertical sync is the time on the TV when the electron gun swings from the bottom of the screen to the top.

There is some time during the horizontal sync as well (although small) if the programmer is clever. Again, if you are unfamiliar with game programming, horizontal syncs are when the TV’s electron gun swings from the far right of the tube to the far left of the tube to draw the next line. The horizontal sync is often spent determining what data to write during the next line, so it is usually not practical to do any game logic, sound, gamepad sampling, etc. during this time. It is important to note that the timing for writing an image to a TV is precise. Even one clock-cycle difference can result in distortion of the image or no image at all. Thus, interrupts cannot be used while drawing an image because it will affect the video timing.

While there is nothing wrong with these implementations, the game programmer is limited in that the only time he or she has to work with is during the vertical sync. Things also start to get complicated when we consider conditions like what happens when both player and opponent have a score of four and push the button within the same video frame. Remember that we won’t be able to check gamepad and EtherX until the vertical sync. So if both happened within the same frame, we would have no way of knowing who actually won. It would appear as though they both happened at the same time, and the game logic would be forced to declare a tie.

# MULTICORE APPROACH USING THE PROPELLER

The Propeller, by contrast, would not need to wait until the vertical sync to sample the gamepad, check the EtherX card, play a new sound, etc. All of these things happen in a different cog in parallel with one another and completely independent of each other. Let’s see the “Button Masher” code and discuss some of the important points of the implementation.

Real quick, let’s break down what cogs will handle what.

+   - Cog 0—Boots into the Spin interpreter by default and will start the drivers for our I/O peripherals and handle our game logic
+   - Cog 1—Gamepad (NES controller) driver
+   - Cog 2—EtherX SPI driver
+   - Cog 3—TV driver (NTSC)
+   - Cog 4—Graphics driver; provides methods like drawing shapes and displaying text on the TV