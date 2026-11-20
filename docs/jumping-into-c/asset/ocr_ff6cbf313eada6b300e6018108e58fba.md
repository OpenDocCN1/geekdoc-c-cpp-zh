another car. To add a new car, you just hook up a new train car to the car in front of it and the car behind it. The connection can be unused if there is no car to hook on to. That would be the equivalent of having a NULL pointer.

Now that we've talked about the concept of creating these kinds of lists, we need to get into some of the details and syntax of how you can use pointers with structures.

# Pointers and structures

To access the fields of a structure through a pointer, you use the '->' operator in place of the '.' operator:

```
p_my_struct->my_field;
```

Each field of a structure has a different memory address, usually a few bytes away from the start of the structure—the arrow syntax computes the exact offset needed to get that particular field of the structure. All other properties of pointers still apply (a pointer points to a piece of memory, don't use an invalid pointer, etc). The arrow syntax is exactly equivalent to writing

```
(*p_my_struct).my_field;
```

But it is much easier to read (and type!) once you get used to it.

If a function takes a pointer to a structure as an argument, then that function is able to modify the memory at the address associated with the structure, allowing it to modify the structure it is given. This works exactly the same way as when you pass an array to a structure. Let's see how this would work with our EnemySpaceShip structure:

```
// this header is needed for NULL; normally it's included by
// other header files, but we don't need any other headers here.
// #include <cstddef>

struct EnemySpaceShip
{
    int x_coordinate;
    int y_coordinate;
    int weapon_power;
    EnemySpaceShip* p_next_enemy;
};

EnemySpaceShip* getNewEnemy ()
{
    EnemySpaceShip* p_ship = new EnemySpaceShip;
    p_ship->x_coordinate = 0;
    p_ship->y_coordinate = 0;
    p_ship->weapon_power = 20;
    p_ship->p_next_enemy = NULL;
    return p_ship;
}

void upgradeWeapons (EnemySpaceShip* p_ship)
{
    p_ship->weapon_power += 10;
}
```