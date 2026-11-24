# Creating from a Pattern

```
ART1Pattern pattern = new ART1Pattern();
pattern.InputNeurons = inputNeurons;
pattern.OutputNeurons = outputNeurons;
BasicNetwork network = pattern.Generate();
```

# Creating from Scratch

```
BasicNetwork network = new BasicNetwork(new ART1Logic());

ILayer layerF1 = new BasicLayer(new ActivationLinear(), false,
    inputNeurons);
ILayer layerF2 = new BasicLayer(new ActivationLinear(), false,
    outputNeurons);

ISynapse synapseF1toF2 = new WeightedSynapse(layerF1, layerF2);
ISynapse synapseF2toF1 = new WeightedSynapse(layerF2, layerF1);
layerF1.Next.Add(synapseF1toF2);
layerF2. Next.Add(synapseF2toF1);

network.TagLayer(BasicNetwork.TAG_INPUT, layerF1);
network.TagLayer(BasicNetwork.TAG_OUTPUT, layerF2);
network.TagLayer(ART1Pattern.TAG_F1, layerF1);
network.TagLayer(ART1Pattern.TAG_F2, layerF2);

network.SetProperty(ARTLogic.PROPERTY_A1, a1);
network.SetProperty(ARTLogic.PROPERTY_B1, b1);
network.SetProperty(ARTLogic.PROPERTY_C1, c1);
network.SetProperty(ARTLogic.PROPERTY_D1, d1);
network.SetProperty(ARTLogic.PROPERTY_L, 1);
network.SetProperty(ARTLogic.PROPERTY_VIGILANCE, v);

network.Structure.FinalizeStructure();
```

# Bidirectional Associative Memory (BAM)

Bidirectional Associative Memory (BAM) is a type of neural network developed by Bart Kosko in 1988. The BAM is a recurrent neural network that works similarly that allows patterns of different lengths to be mapped bidirectionally to other patterns. This allows it to act as almost a two-way hash map. During training the BAM is fed pattern pairs. The two halves of each pattern do not have to be the same length. However, all patterns must be of the same overall structure. The BAM can be fed a distorted pattern on