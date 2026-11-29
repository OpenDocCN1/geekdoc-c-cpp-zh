the rotation widget that shows up by default and hit w , or click on the translation icon at the top-right of the Viewport ). Drag the socket about two-thirds of the way up the blade, as shown in the following figure:

![](bbox=[0.21, 0.19, 0.79, 0.47])

# Figure 12.37: Dragging the WeaponBladeLSocket up the Blade

Now we have a socket to attach the box to as well as another socket we placed at a spot on the blade. We will use this socket shortly as a location at which to spawn the hit particles. Since the Character and the Enemy share the same skeleton, we only need to do this once.

+   15. Now we will define the above functions in BaseCharacter.cpp .

First, add:

```
void ABaseCharacter::ActivateCollision()
{
    SwordCollisionBox-
    >SetCollisionEnabled(ECollisionEnabled::QueryOnly);
}
```

```
void ABaseCharacter::DeactivateCollision()
{
    SwordCollisionBox-
    >SetCollisionEnabled(ECollisionEnabled::NoCollision);
}
```