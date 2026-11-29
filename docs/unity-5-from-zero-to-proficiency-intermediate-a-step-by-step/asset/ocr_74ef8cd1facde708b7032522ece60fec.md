Before we can add this timer, we need to set the reload time for each weapon; please add the following code at the end of the the Start method, for the script ManageWeapons:

```
reloadTime [WEAPON_GUN] = 2.0f;
reloadTime [WEAPON_AUTO_GUN] = 0.5f;
reloadTime [WEAPON_GRENADE] = 3.0f;
```

In the previous code, we indicate that it will take 2 seconds for the gun to reload, 5 seconds for the automatic gun to reload, and 3 seconds to be able to throw another grenade.

+   Please add the following code at the beginning of the Update method:

```
if (timerStarted)
{
    timer += Time.deltaTime;
    if (timer >= reloadTime [currentWeapon])
    {
        timerStarted = false;
        canShoot = true;
    }
}
```

+   In this code, if the timer is started (this will happen just after a weapon has been used), we increase the time.

+   Once the time reaches the reload time for the current weapon, we can then stop the timer, and make it possible for the player to shoot again.

So let's test this system; before we do so, let's modify the code slightly so that we have enough ammunition for the automatic gun. Please modify the following code in the Update method:

```
if (Input.GetKeyDown(KeyCode.F))
{
    if ((currentWeapon == WEAPON_GUN || currentWeapon == WEAPON_AUTO_GUN) && ammo [currentWeapon] >=1 && canShoot)
    {
```

In the previous code, we check whether the gun or the automatic gun are selected, that we have enough ammunitions and that the current weapon can be used (i.e., when the reload time has elapsed).

We can also modify the number of initial ammunitions for the automatic gun, by modifying the code in the Start method as follows (new code in bold):