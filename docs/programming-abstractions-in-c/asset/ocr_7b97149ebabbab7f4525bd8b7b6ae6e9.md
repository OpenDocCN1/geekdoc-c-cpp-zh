# 5.4 The Map class

This section introduces another generic collection called a *map*, which is conceptually similar to a dictionary. A dictionary allows you to look up a word to find its meaning. A map is a generalization of this idea that provides an association between an identifying tag called a **key** and an associated **value**, which may be much larger and more complicated structure. In the dictionary example, the key is the word you’re looking up, and the value is its definition.

Maps have many applications in programming. For example, an interpreter for a programming language needs to be able to assign values to variables, which can then be referenced by name. A map makes it easy to maintain the association between the name of a variable and its corresponding value. When they are used in this context, maps are often called *symbol tables*, which is just another name for the same concept.

In addition to the `Map` class described in this section, the Stanford libraries offer a `HashMap` class that has almost the same structure and behavior. The `HashMap` class is more efficient but somewhat less convenient to use for certain applications. For now, it’s best to focus on the `Map` class until you understand how maps work in general. You’ll have a chance to learn about the differences between these two implementations of the map concept in Chapter 15.

# The structure of the Map class

As with the collection classes introduced earlier in this chapter, `Map` is implemented as a template class that must be parameterized with both the key type and the value type. For example, if you want to simulate a dictionary in which individual words are associated with their definitions, you can start by declaring a `dictionary` variable as follows:

```
Map<string, string> dictionary;
```

Similarly, if you are implementing a programming language, you could use a `Map` to store the values of floating-point variables by associating variable names and values, as follows:

```
Map<string, double> symbolTable;
```

These definitions create empty maps that contain no keys and values. In either case, you would subsequently need to add key/value pairs to the map. In the case of the dictionary, you could read the contents from a data file. For the symbol table, you would add new associations whenever an assignment statement appeared.