# Listing 7.3: An Empty Encog EG File

```
<Document>
<Header>
<platform>Java</platform>
<fileVersion>1</fileVersion>
<encogVersion>2.3.0</encogVersion>
<modified>Wed Nov 25 12:38:16 CST 2009</modified>
</Header>
<Objects></Objects>
</Document>
```

The above file shows the minimum elements that are necessary for an Encog EG file. Encog EG files consist of two parts. First is the header. The header stores information about the file. The platform specifies what platform created this file. Encog EG files are meant to be interchangeable. Therefore the platform is stored only for tracking purposes. The file version specifies the file format. If the Encog file format is ever updated to the point that it is no longer backward compatible, this number will be incremented. As of Encog version 2.3, the **fileVersion** element is set to one. The Encog version that created this file is also kept, for informational purposes. Finally, the header element also stores the last modified date. This date is stored in a platform dependant way and is not used by Encog.

After the Header is the objects collection. Encog objects will be stored inside of the objects collection. In this section we will see how two different Encog objects are stored and how neural networks and training data are stored. We will begin with how a neural network is stored.

# How a Neural Network is Stored

The Encog **BasicNetwork** class is designed to be very flexible. It can contain many different forms properties, layers, layer tags and other objects. The format that the **BasicNetwork** is saved to XML as it does not exactly match the in-memory object. This allows some flexibility for upgrades to Encog and does not break the file format.

This section is not meant to be an exhaustive definition of the Encog EG file format. Rather, it will highlight some of the more commonly used Encog objects, which should give you an idea of how Encog EG files are structured.