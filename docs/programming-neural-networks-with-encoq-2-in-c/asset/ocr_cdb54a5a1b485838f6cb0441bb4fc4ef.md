We will examine a neural network that has been trained for the XOR operator, as well as the training data for the XOR operator. The **BasicNetwork** XML tag signals the beginning of a saved **BasicNetwork** object. You can see the beginning of this tag here.

```
<BasicNetwork
 id="1"
 native="org.encog.neural.networks.BasicNetwork" description=""
 name="network-1">
```

All Encog objects begin in a very similar way. You can see the **id** listed above. This is a local id to this object. All Encog objects start with an ID of one. If there were a second **BasicNetwork** stored, it too would start with one, as well. The **id** tag is only useful to reference inside of an Encog objects. Any sub-objects, inside of the **BasicNetwork** that might need to be referenced would be assigned successively higher **id** values. The **BasicNetwork** does not need to internally reference sub-objects, so the id values are not really used. However, all Encog objects will start with an **id** of one, and **BasicNetwork** is no exception.

The **native** tag specifies the actual name of the class, on the platform that encoded this object. The native attribute is platform dependant; however, it is rarely used. It simply provides a “fall back” when the object name is unknown.

The **name** attribute is very important. The **name** attribute is how Encog finds the resource type that you are trying to access. No two resources should have the same name.

Next, there is a **layers** list. This list stores the layers of the neural network. Each layer is enclosed in a **layer** tag; they have an ID, which will be used to link the layers together.

```
<layers>
 <layer id="1">
```

This layer contains a **BasicLayer**. This is the most common Encog layer type; however, you may also see **ContextLayer** and **RadialBasisFunctionLayer** layers, as well as others, because Encog is