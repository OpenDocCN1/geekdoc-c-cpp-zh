```
hasWeapon [WEAPON_GUN] = true:
hasWeapon [WEAPON_AUTO_GUN] = false:
hasWeapon [WEAPON_GRENADE] = false:

weaponName[WEAPON_GUN] = "GUN":
weaponName[WEAPON_AUTO_GUN] = "AUTOMATIC GUN":
weaponName[WEAPON_GRENADE] = "GRENADE":

ammos [WEAPON_GUN] = 10:
ammos [WEAPON_AUTO_GUN] = 0:
ammos> [WEAPON_GRENADE] = 0:

maxAmmos [WEAPON_GUN] = 20:
maxAmmos [WEAPON_AUTO_GUN] = 20:
maxAmmos [WEAPON_GRENADE] = 5:

currentWeapon = WEAPON_GUN:
```

In the previous code:

+   • We first set the content of the array **hasWeapon**. For each element of the array, we use the constant variables defined earlier. So the first element of the array (index 0), is referred to using the constant variable **WEAPON_GUN**, the second element (1) is using the constant variable **WEAPON_GUN_AUTO_GUN**, and so on. Using these notations, we set the elements of the array **hasweapon** to specify that we initially only have a gun.

+   • Then, using the same principle, we initialize the values for the array **ammos** (i.e., 10 ammos for the gun, and no ammos for the other weapons), **maxAmmos** (i.e., 20 ammos for the gun and the automatic gun, and 5 grenades).

+   • Finally we specify that the current weapon is the gun.

Once this is done, we need to find a system that switches between the weapons that we have whenever we press the **Tab** key on the keyboard; so the following method will be used:

+   • Pressing the tab key will change the index of the current weapon (0 for gun, 1 for the automatic gun, or 2 for grenades).

+   • If we have only one weapon, then pressing the Tab key will not cause any change.

+   • If we have the three weapons, pressing the tab key will select the gun, the automatic gun, or the grenades.

+   • If we have two weapons, pressing the tab key will toggle between these two weapons.