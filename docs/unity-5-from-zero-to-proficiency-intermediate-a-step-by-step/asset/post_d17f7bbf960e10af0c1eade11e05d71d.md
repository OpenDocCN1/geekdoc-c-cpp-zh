
Please open the script ManageWeapons, and add the following code at the beginning of the class (new code in bold).

```
public class ManageWeapons : MonoBehaviour
{
    private const int WEAPON_GUN = 0;
    private const int WEAPON_AUTO_GUN = 1;
    private const int WEAPON_GRENADE = 2;

    private int activeWeapon = WEAPON_GUN;
    private float timer;
    private bool timerStarted;
    private bool canShoot = true;
    private int currentWeapon;

    private bool[] hasWeapon;
    private int[] ammos;
    private int[] maxAmmo;
    private float[] reloadTime;
    private string[] weaponName;
}
```

In the previous code:

- We first declare a set of three constant variables, WEAPON_GUN, WEAPON_AUTO_GUN, and WEAPON_GRENADE. These variables are constant, so their value will always be the same.
- We then declare four other variables: activeWeapon, timer (this will be used to simulate the reload time), timerStarted (this will be used to check whether the reload has started), canShoot (this will be used to check if the player can shoot or whether the reload time has elapsed).
- Finally we also declare five arrays that will share common properties across weapons including: whether the player has this weapon (hasWeapon), the number of ammos for a particular weapon (ammos), the maximum number of ammos for this weapon (maxAmmo), the reload time (reloadTime), and the name of this weapon (weaponName).

Now, we just need to initialize these variables; so let's add the following code to the Start function:

```
void Start()
{
    ammos = new int[3];
    hasWeapon = new bool[3];
    maxAmmo = new int[3];
    reloadTime = new float[3];
    weaponName = new string[3];
}
```

In the previous code, we initialize all the arrays that we have declared previously; they are initialized using the syntax `new dataType[size]`. Because we only plan on having three different weapons for now, we set a size of 3 for all these arrays.

> Note that each element of the arrays will be accessible using the syntax `arrayName[index]`; for example the first element of the array `ammos` will be accessible using `ammos[0]`; for each array, the first element starts at `0`, so the last element will be, in our case, at the index `2` (i.e., the size of the array minus `1`). Although you can also initialize an array without specifying its size, it is good practice to set its size at the beginning if we know that it will not change overtime.

> Also note that many of the errors related to the use of arrays are often linked to their size. For example, you may try to access an array element at the index `7`, whereas the size of the array is `5`; in this case Unity may display a message telling your that you are “out of bounds” which means that you are trying to access an element that is outside the bounds of this array. We will look into these types of errors later but this is something to keep in mind.

After initializing the arrays we can initialize some of values in these arrays; please add the following code to the `Start` method (after the previous code):

```
hasWeapon[WEAPON_GUN] = true;
hasWeapon[WEAPON_AUTO_GUN] = false;
hasWeapon[WEAPON_GRENADE] = false;

weaponName[WEAPON_GUN] = "GUN";
weaponName[WEAPON_AUTO_GUN] = "AUTOMATIC GUN";
weaponName[WEAPON_GRENADE] = "GRENADE";

ammos[WEAPON_GUN] = 10;
ammos[WEAPON_AUTO_GUN] = 0;
ammos[WEAPON_GRENADE] = 0;

maxAmmo[WEAPON_GUN] = 20;
maxAmmo[WEAPON_AUTO_GUN] = 20;
maxAmmo[WEAPON_GRENADE] = 5;

currentWeapon = WEAPON_GUN;
```

In the previous code:

- We first set the content of the array **hasWeapon**. For each element of the array, we use the constant variables defined earlier. So the first element of the array (index 0), is referred to using the constant variable **WEAPON_GUN**, the second element (1) is using the constant variable **WEAPON_AUTO_GUN**, and so on. Using these notations, we set the elements of the array **hasWeapon** to specify that we initially only have a gun.
- Then, using the same principle, we initialize the values for the array **ammos** (i.e., 10 ammos for the gun, and no ammos for the other weapons), **maxAmmo** (i.e., 20 ammos for the gun and the automatic gun, and 5 grenades).
- Finally we specify that the current weapon is the gun.

Once this is done, we need to find a system that switches between the weapons that we have whenever we press the **Tab** key on the keyboard; so the following method will be used:

- Pressing the tab key will change the index of the current weapon (0 for gun, 1 for the automatic gun, or 2 for grenades).
- If we have only one weapon, then pressing the Tab key will not cause any change.
- If we have the three weapons, pressing the tab key will select the gun, the automatic gun, or the grenades.
- If we have two weapons, pressing the tab key will toggle between these two weapons.

Let's type the corresponding code; please add the following code to the **Update** method (just before the end of this method) in the script **ManageWeapons**:

```
if (Input.GetKeyDown(KeyCode.Tab))
{
    if (hasWeapon[WEAPON_GUN] && hasWeapon[WEAPON_AUTO_GUN] &&
    hasWeapon[WEAPON_GRENADE])
    {
        currentWeapon++;
        if (currentWeapon > 2) currentWeapon = 0;
    }
    else if (hasWeapon[WEAPON_GUN] && hasWeapon[WEAPON_AUTO_GUN])
    {
        if (currentWeapon == WEAPON_GUN) currentWeapon = WEAPON_AUTO_GUN;
        else currentWeapon = WEAPON_GUN;
    }
    else if (hasWeapon[WEAPON_GUN] && hasWeapon[WEAPON_GRENADE])
    {
        if (currentWeapon == WEAPON_GUN) currentWeapon = WEAPON_GRENADE;
        else currentWeapon = WEAPON_GUN;
    }
    else if (hasWeapon[WEAPON_AUTO_GUN] && hasWeapon[WEAPON_GRENADE])
    {
        if (currentWeapon == WEAPON_AUTO_GUN) currentWeapon = WEAPON_GRENADE;
        else currentWeapon = WEAPON_AUTO_GUN;
    }
    else
    {
    }
    print("Current Weapon: " + weaponName[currentWeapon] +
    "(" + ammos[currentWeapon] + ")");
}
```

In the previous code:

- We first check whether the **Tab** key has been pressed.
- If this is the case, we check how many and what types of weapons the player currently has.
- In the case of three weapons, we increase the index of the current weapon; if this count is more than 2 (remember that the index starts at 0 so the third item would be at the index 2) then it is set to 1; this way we can loop through the three weapons (i.e., index goes from 0, to 1, 2, and back to 0).
- In the case where the player has two weapons (gun and automatic gun, gun and grenade, or grenade and automatic gun), we switch between the current and the second weapon.
- Finally if the player has only one weapon, nothing happens.
- We also print a message, in the **Console** window, that indicates the current weapon and the corresponding ammunitions.

Last but not least, you can modify the code in the **Start** method as follows.

```
hasWeapon[WEAPON_AUTO_GUN] = true;
```

Please save your code, and test the scene. As you press the Tab key, you should see the message “Current Weapon: AUTOMATIC GUN (10)” and “Current Weapon: GUN (10)” in the Console window.

Well, our system is working properly; now we just need to link it to the firing system, so that we can shoot depending on the current weapon and ammunitions available for this weapon.

Please modify the **Update** method as follows (new code in bold).

```
if (Input.GetKeyDown(KeyCode.F))
{
    if (currentWeapon == WEAPON_GUN && ammos[WEAPON_GUN] >= 1 &&
        canShoot)
    {
        ammos[currentWeapon]--;
        if (Physics.Raycast(rayFromPlayer, out hit, 100))
        {
            print("The Object " + hit.collider.gameObject.name +
            " is in front of the player");
            Vector3 positionOfImpact;
            positionOfImpact = hit.point;
            Instantiate(sparksAtImpact, positionOfImpact,
            Quaternion.identity);
            GameObject objectTargeted;
            if (hit.collider.gameObject.tag == "target")
            {
                print("hit a target");
                objectTargeted = hit.collider.gameObject;
                objectTargeted.GetComponent<ManageNPC>().gotHit();
            }
        }
        canShoot = false;
        timer = 0.0f;
        timerStarted = true;
        //gunAmmo--;
    }
}
```

In the previous code:

- We check that the key F has been pressed.
- We then check whether the current weapon is a gun and that we have enough ammunitions left.
- If this is the case, we decrease the number of ammunitions and proceed as we did before.
- After we have managed to fire the gun, we set the variable canShoot to false; this is so that the gun can't be fired while it is reloading.
- We then set-up the timer that calculates how much time it will take for the gun to reload; when this timer is up, the player will be able to use the weapon again, provided that there are enough ammunitions. So here, the time (for the timer) is set to 0 and it will then start. These variables timer and timerStarted will be used in the code that we yet need to add in the script.
