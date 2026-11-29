Character movement, and with that, animation. First, we will create our class based on Character and give it the ability to move around.

# Implementing Character Movement

Character movement involves taking user input, either from the mouse, keyboard, a console Controller, or some other means, and feeding that information into our Character. To do this, we will first need to create our new class based on Character .

# Creating a Class Based on Character

We will now create a new class based on Character .

+   1. In the Content Browser , under Content , create a new folder called Chapter7 . Now maneuver to C++ Classes -> First Game and create a new C++ class based on Character. Call it MainCharacter . Allow Visual Studio to generate the files for this new class.

+   2. Right-click on the newly created MainCharacter class in the Content Browser and create a new Blueprint based on it, called MainCharacter_BP . Place it in the Chapter7 folder. The Blueprint editor should open for MainCharacter_BP . Notice that we already have some components in the Components panel:

![](bbox=[0.35, 0.61, 0.64, 0.77])

Figure 7.16: Components that come with the Character Class

In all classes derived from the Character class, the Capsule Component is the Root Component. You cannot assign another component to be the root. All other components are indirectly attached to the root. You will see an arrow component, which can be