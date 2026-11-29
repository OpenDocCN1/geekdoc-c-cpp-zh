+   We initialize this variable with the position of impact; this position is found using the variable hit.point.

+   We then instantiate a new GameObject (i.e., sparkAtImpact) at this exact position.

The last thing we need to do is to set the variable for the particles to be emitted on impact (sparkAtImpact). We can do this, as we have done before, using the Inspector.

+   Please select the object FirstPersonCharacter (i.e., the object within the object FPSController).

+   In the Inspector window, in the section called ManageWeapons for this object, click on the small circle to the right of the variable SparksAtImpact, as described on the next figure.

![](bbox=[0.11, 0.33, 0.7, 0.42])

Figure 4-4: Adding a new particle effect on impact (part 1)

+   Once this is done, a new window will appear where you can perform a search.

+   Search for the term smoke, using the search field: this should return, amongst other prefabs, the prefab called Smoke.

![](bbox=[0.11, 0.56, 0.48, 0.75])

Figure 4-5: Adding a new particle effect on impact (part 2)

+   Double click on the prefab called Smoke to select it.

+   Once this is done, the Inspector should now list this prefab for the variable SparksAtImpact.