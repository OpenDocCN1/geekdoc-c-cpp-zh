```
hopfieldLogic.CurrentState = pattern1;
int cycles = hopfieldLogic.RunUntilStable(100);
BiPolarNeuralData pattern2 =
(BiPolarNeuralData)hopfieldLogic.CurrentState;
Console.WriteLine("Cycles until stable(max 100): "
+ cycles + ", result=");
Display(pattern1, pattern2);
Console.WriteLine("-----------------------------------");
}
```

```
public void Execute(IExampleInterface app)
{
this.app = app;
HopfieldPattern pattern = new HopfieldPattern();
pattern.InputNeurons = WIDTH * HEIGHT;
BasicNetwork hopfield = pattern.Generate();
HopfieldLogic hopfieldLogic =
(HopfieldLogic)hopfieldLogic;
for (int i = 0; i < PATTERN.Length; i++)
{
hopfieldLogic.AddPattern(ConvertPattern(PATTERN, i));
}
Evaluate(hopfield, PATTERN);
Evaluate(hopfield, PATTERN2);
}
```

The Hopfield example begins by creating a **HopfieldPattern** class. The pattern classes allow for common types of neural networks to be constructed automatically. You simply provide the parameters about the type of neural network you wish to create, and the pattern takes care of setting up layers, synapses, parameters and tags.

```
HopfieldPattern pattern = new HopfieldPattern();
```

This Hopfield neural network is going to recognize graphic patterns. These graphic patterns are mapped on to grids. The number of input neurons will be the total number of cells in the grid. This is the width times the height.

```
pattern.InputNeurons = WIDTH * HEIGHT;
```