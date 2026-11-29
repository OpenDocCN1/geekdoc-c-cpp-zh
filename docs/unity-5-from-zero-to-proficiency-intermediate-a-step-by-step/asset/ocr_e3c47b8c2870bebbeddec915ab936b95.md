# # BUILDING A WEAPON MANAGEMENT SYSTEM WITH ARRAYS

At present, we have a relatively simple weapon management system that works with one weapon. We can collect ammos and also shoot at targets. However, in the next sections, we will be adding more types of weapons (i.e., automatic gun and grenade), so we need to find a way to manage these simply, using structures that make it easy to track the ammunitions for each of them or the time it takes to reload a weapon. So, before even creating new weapons, we will make sure that we have a structure in place that will make it possible to track the following information, for each of them:

+   - Whether the player has this weapon.

+   - The reload time for this weapon.

+   - The name of the weapon.

+   - The ammunitions that the player is carrying (or currently has) for this weapon.

+   - The maximum number of ammunitions that the player can carry for this weapon.

To do so, we will be using a combination of arrays and constant variables. The process will be as follows.

+   - We will create an array for each of the variables that are common across the weapons: an array for the weapons' name, an array for their reload time, an array to check whether the player has this weapon, an array for the corresponding ammunitions, and an array for the maximum number of ammunitions that can be carried for this weapon.

+   - We will then create an index for each of these weapons; for example, a gun could be referred as index 0, the automatic gun could be referred as index 1, and the grenade launcher could be referred as index 2. These indexes will be used to access information in the arrays for a particular weapon.

+   - Whenever the player presses the tab key, we will switch between the active weapons (i.e., the one that the player is carrying).

+   - When the player presses the F key, we check that there is enough ammunition for the current weapons, and then, if this is the case, we fire this particular weapon.

+   - As the player tries to shoot another time, we check the reload time for this particular weapon (e.g., 2 for a normal gun, .5 for an automatic gun, etc.).

+   - When we collect an ammo pack, we check its type, and also update the ammunition levels for the weapon that we currently carry.

So, this is the general principle; now that it is clearer, let's implement the corresponding code.