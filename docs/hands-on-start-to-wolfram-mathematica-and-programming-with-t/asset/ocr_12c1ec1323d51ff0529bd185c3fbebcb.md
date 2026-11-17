```
Manipulate[
 Plot[a*Sin[f*x + ps], {x, 0, 2 Pi}, PlotRange -> 6],
 {{f, 1, "frequency"}, 1, 5, Appearance -> "Labeled"},
 {{a, 3, "amplitude"}, 1, 5, Appearance -> "Labeled"},
 {{ps, 0, "phase shift"}, 0, 2 Pi, Appearance -> "Labeled"}]
```

![](bbox=[0.17, 0.22, 0.71, 0.56])

Obfuscating code can be taken one step further by deleting the input entirely or by copying and pasting just the output (the interactive model) into a separate notebook. In many cases, the interactive model will still function when the notebook is opened, although it will not be operational if it references a function or data that is no longer available at the time of future reuse. The next section outlines ways to make Manipulate statements self-contained so that they include all necessary definitions.

> > Double-clicking the output to hide the input is much more common than deleting it. If you keep the input intact, you can add minor edits later quite easily. If the input is deleted, you would likely have to start over and recreate the Manipulate statement.