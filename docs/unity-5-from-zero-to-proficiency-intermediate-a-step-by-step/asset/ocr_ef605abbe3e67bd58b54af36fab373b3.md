+   - Finally if the player has only one weapon, nothing happens.

+   - We also print a message, in the **Console** window, that indicates the current weapon and the corresponding ammunitions.

Last but not least, you can modify the code in the **Start** method as follows.

```
hasWeapon [WEAPON_AUTO_GUN] = true;
```

Please save your code, and test the scene. As you press the Tab key, you should see the message “Current Weapon: AUTOMATIC GUN (10)” and “Current Weapon: GUN (10)” in the Console window.

Well, our system is working properly; now we just need to link it to the firing system, so that we can shoot depending on the current weapon and ammunitions available for this weapon.

Please modify the **Update** method as follows (new code in bold).