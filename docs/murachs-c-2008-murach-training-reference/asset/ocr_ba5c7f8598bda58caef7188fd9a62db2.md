# # How to work with indexers

In the topics that follow, you'll learn two skills for working with indexers. First, you'll learn how to code an indexer. Then, you'll learn how to throw an argument exception if the argument that's passed to the indexer isn't valid.

# # How to create an indexer

As figure 13-3 shows, an *indexer* is a special type of property that lets you create classes that represent collections of objects. An indexer lets other classes that use the class access a specific item in the collection by specifying an index value.

The first example in this figure shows an indexer for the ProductList class. This class starts by declaring a private List<> field named products. This list will be used to store products within a ProductList object. Then, an indexer with the type Product is declared. Notice that this indexer is not given a name. Instead, it uses the default keyword to indicate that it's the default property for the class. As you'll see in a minute, that means that you don't have to code a property name when you call the indexer. The default keyword is followed by the data type for the index used by the indexer enclosed in brackets.

Like any other property, an indexer can provide get and set accessors. For example, the get accessor in the first example uses an integer index to return a Product object from the products list based on its position in the list. Conversely, the set accessor allows you to assign a Product object to the products list at the specified integer index.

The second example in this figure shows another possible indexer for the ProductList class. This indexer varies from the first one in two ways. First, it doesn't include a set accessor, so it provides read-only access to the products list. Second, it uses a string index that provides for accessing the products by product code. To do that, this get accessor uses a for each loop to search the products list, and it returns the first product whose Code property matches the index value. If no match is found, nullptr is returned.

The third example in this figure shows how you can use these indexers. The first two statements create a new ProductList object and add a product to it using the Add method. Then, the next two statements use the two indexers in this figure to retrieve the product from the list by index and by product code. Finally, the last statement in this group uses the set accessor to replace an old product in the list with a new product at the index specified by the variable i.