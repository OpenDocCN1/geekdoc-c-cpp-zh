```
get;
}

bool IsConnectedTo(ILayer layer);
void Process(INeuralData pattern);
INeuralData Recur();
}
```

As you can see there are a number of methods that must be implemented to create a layer. We will now review some of the more important methods.

The **AddNext** method is used to connect another layer to this one. The next layer is connected with an **ISynapse**. There are two overloads to the **AddNext** method. The first allows you to simply specify the next layer and a **WeightedSynapse** is automatically created to connect the new layer. The second allows you to specify the next layer and use the **SynapseType** enumeration to specify what type of synapse you would like to connect the two layers. Additionally, the **AddSynapse** method allows you to simply pass in an already created **ISynapse**.

The **Next** property can be called to get an **IList** of the **ISynapse** objects used to connect to the next layers. Additionally the **NextLayers** property can be used to determine which layers this **ILayer** is connected to. To see if this **Layer** is connected to another specific **ILayer** call the **IsConnectedTo** method.

The **Threshold** property allows access to the threshold values for this layer. The threshold values are numeric values that change as the neural network is trained, together with the weight matrix values: they form the long-term memory of the neural network. Not all layers have threshold values: the **HasThreshold** property can be used to determine if a layer has threshold values.

The **Activation** property allows access to the activation function. Activation functions are mathematical functions that scale the output from a neuron layer. Encog supports many different activation functions. Activation functions will be covered in much greater detail in the next chapter.