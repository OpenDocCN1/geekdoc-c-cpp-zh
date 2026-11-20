![](bbox=[0.11, 0.09, 0.89, 0.33])

The SortedByDistance array is now rearranged not by the order in the scene but by distance! Very quick and easy.

# ## 7.9.5 What We've Learned

There has already been a great deal of material in this chapter. Interfaces are sort of like promises to reuse both the same identifier and the same signature that were created in the interface.

This ensures that you always get the same implementation for each class that uses the same interface. It would be a good idea to have as few interfaces as necessary. You shouldn't implement an IMedPack interface and an IShieldPowerup interface. What should be implemented is an IPickup interface. An IPickup would cover anything that your player could pick up. An interface should be less specific, not more specific.

Likewise, an IWeapon would be fine to cover anything that shoots, needs to hold ammo, and does anything that a weapon is used for. The IPickup could hold information for incrementing ammo, health, armor, or anything else. Classes implementing the IPickup interface could decide which they are incrementing, allowing for one or all of the stats to be adjusted when the item is picked up.

We'll get into a few common-looking setups later on when we look at game design patterns. For now try to think on your own what sort of interfaces you'll be implementing.

# ## 7.10 Class Constructors Revisited

Interfaces provide a system to ensure that a class is talked to in a specific way. When we start building more complex classes, we need to use an apparatus to ensure a consistent creation of the class. When starting a game where zombies are spawned and chase after the player, we might begin with a single zombie type. Later, we'd want to change this up for more variety. Modifying the amount of damage to destroy a zombie or change its size, shape, and model would all need to be modified according to specific parameters.

When working with a team, you're going to be needing to make sure that the class you're writing is created consistently. If you allow one programmer to directly set the hit points and another one to modify its armor instead, then you might get some unexpected behavior between the two monsters. This could be mitigated by enforcing a specific interface. You set up a specific set of parameters that must be used to properly modify a zombie.