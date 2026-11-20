```
if (isHuman)
{
    humans.Add(go);
    if (isZombie)
    {
        zombies.Add(go);
    }
}
GameObject[] theZombies = new GameObject[zombies.Count];
zombies.CopyTo(theZombies);
foreach (GameObject z in theZombies)
{
    //check distance in zombie to all humans
    foreach (GameObject h in humans)
```

In the array list you'll notice Humans were added. The gate catching isZombie must be true for the humans to be added to the zombie list. The HumansWithStates class inherited from ZombieWithStates, so in a sense, they are zombies with added or modified features. In the statements where humans and zombies get their components from the game object both prove true with humans. A cast from zombie to human gets inferred so isZombie is always true.

The isHuman cast is only true when the component is a Human since it's an evolution of the Zombie. If you were to use object instead of ZombieWithStates then you'd add every type of component and object in the scene, transforms, lights, cameras, etc. The object class is the base class of every construct in the scene. The HumansWithStates class is based on ZombieWithStates so the isZombie gate adds humans to the zombies Arraylist. So, after the first update, you get an array of 22 objects on the first Update with both humans and zombies.

```
if (isHuman)
{
    humans.Add(go);
    continue; // added to skip the zombies.Add(go); statement.
}
```

To avoid that you can add a continue; jump statement to finish the loop early and skip any following statements in the foreach loop. As an alternative you could also use the following condition to add the game object to the zombies ArrayList.

```
if (isHuman && isZombie)
{
    zombies.Add(go);
}
```

The statement can be read as: if value isHuman is false and value isZombie is true; add go to the zombies list. Running the code again in the debugger will need a re-build of the code.

![](bbox=[0.35, 0.83, 0.65, 0.9])