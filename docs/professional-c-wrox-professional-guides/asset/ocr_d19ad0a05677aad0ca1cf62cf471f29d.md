Now consider it as a has-a relationship.
MultiHash is its own class, but it contains a Hashtable object. It probably has an interface very similar to Hashtable, but it need not be the same. Behind the scenes, when a user adds something to the MultiHash, it is really wrapped in a collection and put in a Hashtable object. This also seems perfectly reasonable and is shown in Figure 3-6.

![](bbox=[0.48, 0.1, 0.88, 0.2])

So, which solution is right? There's no clear answer, though one of the authors, who has written a MultiHash class for production use, viewed it as a has-a relationship. The main reason was to allow modifications to the exposed interface without worrying about maintaining hash table functionality. For example, in Figure 3-6, the get behavior was changed to getAll, making it clear that this would get all values for a particular key in a MultiHash. Additionally, with a has-a relationship, you don't have to worry about any hash table functionality bleeding through. For example, if the hash table class supported a behavior that would get the total number of values, it would report the number of collections unless MultiHash knew to override it.

That said, one could make a convincing argument that a MultiHash actually is a Hashtable with some new functionality, and it should have been an is-a relationship. The point is that there is sometimes a fine line between the two relationships, and you will need to consider how the class is going to be used and whether what you are building just leverages some functionality from another class or really is that class with modified or new functionality.

The following table represents the arguments for and against taking either approach for the MultiHash class.

| | IS-A | HAS-A |
|---|---|---|
| Reasons For | • Fundamentally, it's the same abstraction with different characteristics.<br>• It provides (almost) the same behaviors as Hashtable. | • MultiHash can have whatever behaviors are useful without needing to worry about what behaviors Hashtable has.<br>• The implementation could change to something other than a Hashtable without changing the exposed behaviors. |
| Reasons Against | • A hash table by definition has one value per key. To say MultiHash is a hash table is blasphemy!<br>MultiHash overrides both behaviors of Hashtable, a strong sign that something about the design is wrong.<br>• Unknown or inappropriate properties or behaviors of Hashtable could "bleed through" to MultiHash. | • In a sense, MultiHash reinvents the wheel by coming up with new behaviors.<br>• Some additional properties and behaviors of Hashtable might have been useful. |