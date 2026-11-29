-1 for Bone Depth . Now Brach Filters has three elements, as seen in the following figure:

![](bbox=[0.3, 0.14, 0.7, 0.44])

Figure 9.18: Three Array Elements for Branch Filters

Now, the Character runs around just fine, attacking with the upper half of the body while the legs continue to run. We now have attacking functionality! We are ready to implement attacking in C++.

# Adding Attack Code

We will need to create a function for attacking. For a PC game, a typical user input for attacking is the left mouse button. We will use that for this game.

# Adding the LMBDown Action Mapping

Since we only wish to know the moment the left mouse button is pressed, we can use an Action Mapping , rather than an Axis Mapping . Remember, an Action Mapping fires off once, whereas an Axis Mapping fires each frame, passing a float value based on the state of the button being pressed. Go to Edit -> Project Settings -> Input and add a new Action Mapping . Call this one LMBDown , for “left mouse button down.” Set the input to the Left Mouse Button .