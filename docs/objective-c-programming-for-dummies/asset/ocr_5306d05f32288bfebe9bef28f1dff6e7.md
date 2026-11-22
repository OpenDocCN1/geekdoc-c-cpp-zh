# The Birth of an Object

# In This Chapter

+   - Understanding how objects are created
+   - Knowing what it means to allocate an object
+   - Finding out the standard way to do initialization
+   - Working with initialization and superclasses and subclasses

Until now, you have been doing initialization on an ad hoc basis,
using initialization methods such as these:

```
- (void) createTransaction: (double) theAmount
    forBudget: (Budget *) aBudget;
- (void) createBudget: (double) aBudget
    withExchangeRate: (float) anExchangeRate;
```

A standard way exists to do initialization, however — one designed to work
in a class hierarchy that ensures that all the superclasses and subclasses are
initialized properly.

In this chapter, I show you how to implement these standard initialization
methods. First, though, you must allocate memory for the new object, as
described in the first section of this chapter.

# Allocating Objects

To create an object in Objective-C, you must do the following:

+   1. Allocate memory for the new object.
+   2. Initialize the newly allocated memory, as described in the next section.