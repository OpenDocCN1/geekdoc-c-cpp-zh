![](bbox=[0.135, 0.103, 0.625, 0.435])

Like most everything in Mathematica, the output from commands can be customized through the use of options. If you want to force Mathematica to use a particular control type, the **ControlType** option can be used with values such as **Setter**, **Slider** and **RadioButtonBar**. For example, if you add **ControlType -> RadioButtonBar** between the two closing curly braces in the last parameter specification in the preceding example, Mathematica will create a row of radio buttons to set the value of **function** instead of giving you a drop-down menu.

```
Manipulate[
Plot[function[frequency * x + phase], {x, 0, 2 Pi}],
{frequency, 1, 5},
{phase, 1, 10},
{function, {Sin, Cos, Tan, Csc, Sec, Cot}, ControlType -> RadioButtonBar}]
```