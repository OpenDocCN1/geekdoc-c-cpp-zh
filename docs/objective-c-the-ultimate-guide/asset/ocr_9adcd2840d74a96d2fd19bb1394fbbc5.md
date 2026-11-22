# # Functional Programming

# ## IN THIS CHAPTER

+   - Writing Methods
+   - Project-based Samples

In the previous chapter, we discussed interface and API in Objective-C, and in this chapter, we will cover functional programming.

Object-functional programming is a programming technique that emphasizes object transformation and employs both object-oriented and functional tools and ideas to do this. The creation of effects in general and the modification of objects and object references in particular rarely occurs, as transparently as feasible to other parts of the code and as far away from transformational code as practicable.

Data and behavior are brought together, and access modifiers are utilized to enable only reasonable dependencies wherever feasible. Functional features and many features traditionally provided more frequently by functional languages are used to avoid mutation of object and object references as much as possible and easily remain modular even in the small, for example, with functions as a lightweight alternative to the Strategy Pattern. As is typical for functional programming, the software is separated into code mostly devoid of effects and code-producing effects, with effects being as transparent to other parts of the code as possible; this ensures that large portions of the code are unaffected by the disadvantages that effects entail, such as for local understandability and modular composability.