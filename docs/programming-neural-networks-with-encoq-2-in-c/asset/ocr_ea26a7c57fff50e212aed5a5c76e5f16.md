ideal will contain valid values. Unsupervised training data does not contain any value for the ideal tag.

```
<Item>
    <Input>0,0</Input>
    <Ideal></Ideal>
</Item>
```

The rest of the XOR training items are handled similarly.

```
<Item>
    <Input>1,0</Input>
    <Ideal>1</Ideal>
</Item>
<Item>
    <Input>0,1</Input>
    <Ideal>1</Ideal>
</Item>
<Item>
    <Input>1,1</Input>
    <Ideal>0</Ideal>
</Item>
</TrainingData>
```

You have now seen how to store a neural network and training data. This demonstrates the basis of storing data in an Encog EG file. Most other data types in Encog follow a similar pattern. The best way to see how an Encog object is stored is to model it in the Encog Workbench, and then examine the XML file.

# Summary

In this chapter you saw how to persist Encog objects. Encog provides two methods by which you can persist objects. Objects may be persisted by using either the Encog EG XML format, or by using .Net Serialization.

The Encog EG XML format is the preferred means for saving Encog neural networks. The EG file can contain several Encog objects. These objects are accessed using their resource name. The EG file can be interchanged between any platform that Encog supports.

Encog also allows you to use .Net Serialization to store your objects to disk or a stream. .Net Serialization is more restrictive than Encog EG files.