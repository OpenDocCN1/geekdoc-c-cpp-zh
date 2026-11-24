Some INeuralLogic classes require specific layer types. For the INeuralLogic classes to find these layers, the layers must be tagged. Tagging allows a type to be assigned to any layer in the neural network. Not all layers need to be tagged.

Neural network properties are stored in a collection of name-value pairs. They are stored in a simple IDictionary structure. Some INeuralLogic classes require specific parameters to be set for them to operate. These parameters are stored in the neural network properties.

Neural networks are constructed of layers and synapses. There are several different types of layers and synapses, provided by Encog. This chapter will introduce all of the Encog layer types and synapse types. We will begin by examining the Encog layer types.

# Understanding Encog Layers

There are a total of three different layer types used by Encog. In this section we will examine each of these layer types. All three of these layer types implement the ILayer interface. As additional layer types are added to Encog, they will support the ILayer interface as well. We will begin by examining the ILayer interface.

# Using the Layer Interface

The ILayer interface defines many important methods that all layers must support. Additionally, most Encog layers implement a constructor that initializes that unique type of layer. Listing 2.1 shows the ILayer interface.

# Listing 2.1: The Layer Interface

```
public interface ILayer : ICloneable, IEncogPersistedObject
{
    void AddNext(ILayer next);
    void AddNext(ILayer next, SynapseType type);
    void AddSynapse(ISynapse synapse);
    INeuralData Compute(INeuralData pattern);

    IActivationFunction ActivationFunction
    {
        get;
    }
```