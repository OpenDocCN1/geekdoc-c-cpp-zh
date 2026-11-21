C = C_0 e^{-30t/m}

where C_0 is the initial concentration of insulin, t is the time in minutes, and m is the mass of the person in kilograms. Write a script that will graphically show how the weight of the person influences the time for insulin to be cleared from the body.

It will show in a 2 x 1 subplot the concentration of insulin for two subjects—one who weighs 120 lb, and one who weighs 300 lb. For both, the time should increment from 0 to 4 minutes in steps of 0.1 minute, and the initial concentration should be 85. The concentration over time will be shown in each subplot, and the weight of the person should be in the title. The conversion factor is 1 lb = 0.4536 kg. To better compare, use consistent axes for both plots.

+   4. Write a function `submin` that will receive two function handles as input arguments, and will display in one Figure Window plots of these two functions, with the function names in the titles. Use the default axes. The function will create an x vector that ranges from 1 to n (where n is a random integer in the range from 4 to 10). For example, if the function is called as follows:

```
>> subfnfn (@sqrt, @exp)
```

and if the random integer for n was 9, the Figure Window would look like the image shown in Figure 11.29.

![](bbox=[0.11, 0.53, 0.72, 0.88])

FIGURE 11.29 Subplot using function handles