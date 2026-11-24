network is good at classification. This network type was covered in Chapter 14.

# Network Diagram

![](bbox=[0.17, 0.2, 0.29, 0.5])

# Creating from a Pattern

```
CPNPattern pattern = new CPNPattern();
pattern.setInputNeurons( inputNeurons );
pattern.setInstarCount( instarNeurons );
pattern.setOutstarCount( outstarNeurons );
BasicNetwork network = pattern.Generate();
```

# Creating from Scratch

```
ILayer input, instar, outstar;

BasicNetwork network = new BasicNetwork();
network.AddLayer(input = new BasicLayer(new ActivationLinear(),
false,
inputCount));
network.AddLayer(instar = new BasicLayer(new
ActivationCompetitive(),
false,
instarCount));
network.AddLayer(outstar = new BasicLayer(new ActivationLinear(),
false,
outstarCount));
```