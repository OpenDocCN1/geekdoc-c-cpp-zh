```
Cycles until stable(max 100): 2, result=
o o o o o   ->   o   o   o   o
o o o o o   ->   o   o   o   o
o o o o o   ->   o   o   o   o
o o o   o o o   ->   o   o   o   o
o o o o   o o o   ->   o   o   o   o
o o o   o   o   ->   o   o   o   o
o   o o o o   ->   o   o   o   o
o o   o o o   ->   o   o   o   o
o o o   o o o   ->   o   o   o   o
o o o   o o o   ->   o   o   o   o
```

```
Cycles until stable(max 100): 2, result=
o o o o o o o o o o   ->   o o o o o o o o o o
o   o   o   ->   o   o o o o o   o
o   o   o   ->   o   o o o o o   o
o   o   o   ->   o   o   o   o   o
o o o   o   ->   o   o   o   o   o
o   o o   o   ->   o   o   o   o   o
o   o   o   ->   o   o   o o o o   o
o   o   o   ->   o   o o o o o o   o
o   o   o   ->   o   o o o o o o   o
o o o o o o o o o o   ->   o o o o o o o o o o
```

As you can see, the neural network can recognize the distorted values as well as those values with which it was trained. This is a much more comprehensive test than was performed in the previous section. This is because the network is evaluated with data that it has never seen before.

When the Hopfield neural network recognizes a pattern, it returns the pattern that it was trained with. This is called autoassociation.

The program code for the **Evaluate** method will now be examined. This shows how to present a pattern to the neural network.

```
public void Evaluate(BasicNetwork hopfield,
 String[][] pattern)
 {
```

First the logic object is obtained.

```
HopfieldLogic hopfieldLogic =
(HopfieldLogic)hopfield.Logic;
```