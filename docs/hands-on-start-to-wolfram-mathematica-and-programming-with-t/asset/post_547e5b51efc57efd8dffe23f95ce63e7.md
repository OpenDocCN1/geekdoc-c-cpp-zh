
The arrow (→) in the PlotRange option is constructed by using the hyphen (-) and the greater-than symbol (>), which Mathematica then formats into the arrow.

```
Manipulate[
Plot[a*Sin[x], {x, 0, 2 π}, PlotRange -> {-11, 11}],
{a, 1, 10}]
```

![](img/60910083cb2403a38f4aea323205abb9_101_0.png)

In the preceding example, the Plot function now spans two lines as a result of adding the PlotRange option. Notice how the PlotRange line is nicely indented to show that it is part of the Plot statement, while the list with the amplitude parameter is indented to show that it is an argument that belongs with the Manipulate command. You should experiment with deleting and adding extra line breaks like this based on your preference for how the code looks.

Since the plot range is now fixed, adjusting a appears to stretch or flatten the plot, which may be the desired behavior for this model to show.

## Optimizing Performance for 3D Graphics

When 3D graphics are manipulated with controllers like slider bars, they may appear jagged while the controllers are being moved, and then smooth again when the controllers are released. The following example shows this behavior in action.

```
Manipulate[
Plot3D[Sin[a x y], {x, -2, 2}, {y, -2, 2}],
{a, 1, 5}]
```

![](img/60910083cb2403a38f4aea323205abb9_102_0.png)

Mathematica's default behavior is to optimize the performance while the controller is being moved, and then to optimize the appearance once the controller is released. This allows a fast interaction between users and the controllers, and nicely rendered results when finished. However, if rendering is more important than fast interaction, then the use of options like PerformanceGoal can be handy.

```
Manipulate[
Plot3D[Sin[a x y], {x, -2, 2}, {y, -2, 2}, PerformanceGoal -> "Quality"],
{a, 1, 5}]
```

![](img/60910083cb2403a38f4aea323205abb9_103_0.png)

Now when the slider bar is dragged, the appearance of the plot remains smooth. The tradeoff is that the slider bar may be slightly less responsive than it was in the preceding example.

## Labeling Controllers and Displaying Current Values

**Manipulate** creates a unique controller for each parameter that can be manipulated. By default, Mathematica will use the name of the parameter when it labels its corresponding controller, so if the parameter is named **frequency**, then “frequency” is what the label for the controller will say.

There are times, though, when it is desirable to name the parameter one thing and to have the controller label display something else. A user might do this to save on keystrokes: use a short variable name, like **f**, for a parameter, but then label the control for **f** with something different, like “frequency,” to improve readability of the model.

Labeling is also useful in situations where the label is comprised of multiple words. Since a parameter in Mathematica has to be a single symbol without spaces, a parameter cannot be named something like **phase shift**. However, a parameter could be named **ps**, and then the label corresponding to the controller for **ps** could be given as “phase shift.”

To label a controller, a set of nested braces is used in the parameter specification, and values are entered as follows.

```
{ {parameter, initial value, "parameter label"}, minimum, maximum}
```

Using this idea, an example from earlier in this chapter could be modified to use different parameter names and labels for each of the controllers.

```
Manipulate[
Plot[fn*f*x + ps], {x, 0, 2 π}],
{{f, 1, "frequency"}, 1, 5},
{{ps, 1, "phase shift"}, 1, 10},
{{fn, Sin, "function"}, {Sin, Cos, Tan, Csc, Sec, Cot}}]
```

![](img/60910083cb2403a38f4aea323205abb9_104_0.png)

The labels appear to the left of each controller, and the actual names of the parameters—in this case, f, ps and fn—are not visible in the output at all.

> You do not have to make the initial value of the parameter the same as the lower bound of the controller; you can set the initial value to be, say, 3 for a controller that ranges from 1 to 5.

Another useful option to set for the controllers is Appearance->"Labeled", which will display the current value of the parameter to the right of its Animation Controls button. (There is no need to set this option for the fn parameter, since the function name is already displayed within the controller as part of the buttons.)

```
Manipulate[
Plot[fn[f*x + ps], {x, 0, 2 π}],
{{f, 1, "frequency"}, 1, 5, Appearance -> "Labeled"},
{{ps, 1, "phase shift"}, 1, 10, Appearance -> "Labeled"},
{{fn, Sin, "function"}, {Sin, Cos, Tan, Csc, Sec, Cot}}]
```

![](img/60910083cb2403a38f4aea323205abb9_105_0.png)

## Creating an Interactive Plot Label

While labeling individual controllers in a Manipulate can be useful, it can also be desirable to create an interactive plot label that takes all of these labels into consideration and prints a single expression, like the equation of the function being graphed.

The following example plots Sin[f*x], where f is a manipulable parameter. The controller for f uses the Appearance->"Labeled" option setting to print its values to the right of the controller, which is helpful, but the user is still required to examine the code to ascertain exactly what function is being plotted.

```
Manipulate[
 Plot[Sin[f*x], {x, 0, 2 π}],
 {{f, 1, "frequency"}, 1, 5, Appearance -> "Labeled"}]
```

![](img/60910083cb2403a38f4aea323205abb9_106_0.png)

Creating an interactive plot label can make the function being plotted more obvious. First, a quick explanation of the PlotLabel option is necessary. PlotLabel is an option for Plot (and other plotting commands) that prints a label at the top of the plot. PlotLabel expects a string to be passed as its option setting. A string in Mathematica is enclosed with quotation marks.

```
Plot[Sin[x], {x, 0, 2 π}, PlotLabel -> "My plot of sin(x)"]
```

![](img/60910083cb2403a38f4aea323205abb9_106_1.png)

Strings can also be joined together with the <> operator. This is useful when constructing a single string from multiple pieces of information that might be coming from different places.

```
Plot[Sin[x], {x, 0, 2 π}, PlotLabel -> "My plot of " <> "sin(x)"]
```

![](img/60910083cb2403a38f4aea323205abb9_107_0.png)

To create an interactive plot label, the PlotLabel option has to be hooked up to the same parameters as the Manipulate command. By using the same parameter symbol name, when the plot is manipulated, its plot label will simultaneously update. However, the PlotLabel option expects a string, and parameters in Manipulate commands are generally not strings. A trick is to use the ToString command to convert an expression to a string, and then to use <> to hook multiple strings together.

```
Manipulate[
Plot[Sin[f*x], {x, 0, 2 π}, PlotLabel -> "sin(" <> ToString[f] <> " x")],
{{f, 1, "frequency"}, 1, 5, Appearance -> "Labeled"}]
```

![](img/60910083cb2403a38f4aea323205abb9_107_1.png)

The same approach can be used to create an interactive plot label that updates based on the values of several manipulable parameters.

```
Manipulate[
Plot[Sin[f*x + ps], {x, 0, 2 π},
PlotLabel -> Row[{"sin" <> ToString[f] <> "x +" <> ToString[ps] <> ")"}],
{{f, 1, "frequency"}, 1, 5, Appearance -> "Labeled"},
{{ps, 1, "phase shift"}, 1, 6, Appearance -> "Labeled"}]
```

![](img/60910083cb2403a38f4aea323205abb9_108_0.png)

> The <> symbol is actually shorthand for a command named StringJoin, but since it is used so often, the symbolic shorthand form exists. There are other commands like this in Mathematica with symbolic shorthand forms, so if you see a symbol you do not recognize, you can search the documentation to find the corresponding formal command name.

## Hiding Code

Manipulate commands especially lend themselves to hidden code because the input that created the model is usually not as important as the model itself. Like other situations where hidden input is desirable, simply double-click the cell bracket containing the output (the interactive model created by Manipulate) to hide the corresponding input.
