In Collision Enabled , Select No Collision . Press Play and and make sure the Output Log is open. Watch the cube bounce off the capsule, but pass through the Box Collision. Our overlap message was not printed to the Output Log .

# Query Only (No Physics Collision)

Now change the Box Component's Collision Enabled to Query Only (No Physics Collision) . Press Play and watch the cube behave in the same manner. We don't get our message. Why not? The reason is because we must enable Overlap Events on the cube. With the Shape_Cube selected in the world, in the Details panel, under Collision , check the box by Generate Overlap Events . Now press Play . You will see the log message in the Output Log from our BeginOverlap function. So this option must be checked on any object that you wish to trigger Overlap Events. If you go back into the OverlapActorBP Blueprint, select the OverlapBox and uncheck the Generate Overlap Events box there, you will disable Overlap Events for the box itself, thus preventing BeginOverlap from ever being fired, no matter what objects overlap with it.

# Physics Only (No Query Collision)

Now change the Box Component's Collision Enabled to Physics Only (No Query Collision) . Press Play and watch the cube land on the Box Collision.

# Collision Enabled (Query and Physics)

We will now see how Collision Enabled (Query and Physics) works. We will be using it on the Capsule Component, however, since we have already set up a Hit Event for it. Set the Box Component to No Collision . Then set the PickupMesh Collision Presets to Custom... and set Collision Enabled to Collision Enabled (Query and Physics) .

Now before we test this out, we must make sure the Capsule Component is set to generate Hit Events. With the PickupMesh