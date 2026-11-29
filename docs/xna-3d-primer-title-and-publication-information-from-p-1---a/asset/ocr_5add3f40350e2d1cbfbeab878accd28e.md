The game produces the screen shown in Figure 7:

![](bbox=[0.333, 0.146, 0.666, 0.406])

# Figure 7

This camera keeps three private fields as “ingredients” that describe where the camera should be positioned and facing relative to the object that it is following. If using a 3D model from a 3D design program, it’s common that these vectors are set in the model data as a special object. The View matrix is created by applying the same matrix transform to the position, target, and up Vectors as the target object. Indeed, the Transform matrix for the orbiting diamond is nearly identical to the camera transform.

```
Matrix satellite = Matrix.Identity
    * Matrix.CreateScale(orbitScale)
    * Matrix.CreateRotationY(orbitSpin)
    * Matrix.CreateTranslation(0f, orbitDistance, 0f)
    * Matrix.CreateFromAxisAngle(orbitAxis, orbitRotation);
```

# ViewPorts

Many games need more than one camera. Multiplayer games often include a split-screen option to support two or more players on the same screen. Inca Blocks requires four cameras during the game play to show the board, current piece, available pieces, and the player’s Xbox Live Avatar. The ViewPort structure is designed to make this task a breeze.

In simple terms, a ViewPort is a window inside the game’s main window. In full terms, it is the dimensions of a render-target surface onto which 3D volume projects. A ViewPort is defined by Height,