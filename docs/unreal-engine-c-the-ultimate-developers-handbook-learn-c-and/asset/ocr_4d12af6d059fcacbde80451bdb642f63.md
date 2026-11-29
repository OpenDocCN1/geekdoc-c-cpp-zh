# EditAnywhere in C++.

![](bbox=[0.276, 0.122, 0.722, 0.283])

Figure 9.33: Viewing the Health Variable at Runtime

Next, click in the Viewport and run into the HealthPickup_BP Actor. The value of Health will change from 85.0 to 100.0.

# Creating Hazards

We have created a Pickup that can alter the Character's health by adding a value to it. However, changing the value of HealingAmount to a negative value in the HealthPickup class will have the opposite effect – a negative value will be added, which results in decreasing the Character's Health. This is precisely the behavior we expect from Hazards. Before we use the same code, we must make sure the SetHealth function in the MainCharacter class doesn't allow for the Health variable to become negative. We can change the SetHealth function so that it checks for this condition, and if the value passed in results in a negative Health , we can set the Health to 0. Since this function is growing larger than a simple setter, we will remove the FORCEINLINE keyword and define the function in MainCharacter.cpp . Change the declaration in MainCharacter.h to:

```
void SetHealth(float Amount);
```

And add the following to MainCharacter.cpp , just under the body for the constructor:

```
void AMainCharacter::SetHealth(float Amount)
{
    if (Amount > MaxHealth)
    {
        Health = MaxHealth;
```