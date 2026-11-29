```
}
else if (Amount < 0)
{
    Health = 0;
}
else
{
    Health = Amount;
}
}
```

Now if the value passed in would result in a Health value less than 0, Health is simply set to 0. Now we can use a negative value for the HealingAmount to create a Hazard . Compile the code, then in the Content Browser , in C++ Classes -> FirstGame , right-click on HealthPickup and create a Blueprint class based on it, called HazardPickup_BP and put it in the Chapter9 folder.

For the Mesh , select Shape_QuadPyramid and scale it to the following dimensions:

![](bbox=[0.25, 0.5, 0.75, 0.6])

# Figure 9.34: Scaling the Shape_QuadPyramid to a Spike

Now it looks a bit more dangerous. Change the Material to M_Metal_Chrome :

![](bbox=[0.25, 0.69, 0.75, 0.78])

# Figure 9.35: Changing the Material to Chrome

Now select CollisionVolume(Inherited) in the Components panel. In the Details panel, in the Shape section, set the Sphere Radius to 40.0. This will make the overlap sphere larger without affecting attached components, such as the pyramid. Now in the Components panel,