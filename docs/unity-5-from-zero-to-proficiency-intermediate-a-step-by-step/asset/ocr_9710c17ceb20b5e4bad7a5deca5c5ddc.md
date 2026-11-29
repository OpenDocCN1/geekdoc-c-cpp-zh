About casting: as you will be coding in C#, the compiler will require that every time you create or initialize a variable, that the type of the left side of the equal sign is the same as the type on the right side of the equal sign. Using casting can help to ensure that this condition is fulfilled. If you omit to perform this casting, Unity may throw an error that may look like “Cannot implicitly convert type”. So if you ever get this error message, you may check the types of the variables on either sides of an equal sign and use casting, if need be.

+   We can now save our script.

+   After checking that it includes no errors, we can then drag and drop it on the object called launcher in the Hierarchy window.

There is now one last thing we need to do; that is, dragging and dropping the prefab we have created initially on to the field called projectile in the script that is attached to the launcher.

+   Please select the object launcher in the Hierarchy window.

+   In the Inspector window, you should see that there is an empty field, in the component LaunchProjectile, called projectile.

![](bbox=[0.113, 0.423, 0.681, 0.515])

Figure 3-16: Checking the script LaunchProjectile

+   Please drag and drop the projectile prefab from the Project window to this field; this will effectively set the value of the variable projectile in the script to the prefab, as described on the next figure.

![](bbox=[0.113, 0.649, 0.848, 0.875])

Figure 3-17: Setting a public variable with a prefab