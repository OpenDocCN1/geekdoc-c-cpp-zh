sorts out into a clump of humans wandering away from the zombies.

![](bbox=[0.205, 0.12, 0.795, 0.41])

Once enough humans and zombies have been added, we get a more interesting behavior by limiting how far a human is willing to go to join another human.

```
if (distanceToGo > furthestDistance && distanceToGo < 10)
{
    if(z is HumanState) {
        furthestDistance = distanceToGo;
        furthestGameObject = go;
    }
}
```

This turns into the following grouping habit:

![](bbox=[0.205, 0.62, 0.795, 0.94])