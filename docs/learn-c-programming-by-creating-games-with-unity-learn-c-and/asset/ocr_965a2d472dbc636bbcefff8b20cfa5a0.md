![](bbox=[0.12, 0.06, 0.58, 0.22])

# Figure 4-48: Selecting the sprite called Triangle (part 2)

You can now close the editing mode for the prefab by clicking on the arrow to the left of the prefab obstacle located in the

As you play the scene, you will see that the shape of the obstacles is now triangular.

![](bbox=[0.12, 0.44, 0.85, 0.71])

# Figure 4-49: Using triangular obstacles

You may notice that these obstacles are now slightly above the ground; so we could modify the function addObstacle in the script GenerateObjects as follows (new code in bold):

```
Vector3 positionOfPlayer = GameObject.Find
("player").GetComponent().initialPosition + Vector3.down * .3f;
```