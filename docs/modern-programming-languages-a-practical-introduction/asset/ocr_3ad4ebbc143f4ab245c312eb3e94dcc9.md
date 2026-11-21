![](bbox=[0.162, 0.142, 0.422, 0.842])

# # Chapter 11 A Fourth Look at ML

# ## 11.1 Introduction

You may recall from Chapter 6 that the type bool is not primitive in ML. Although it is a predefined type, it is actually constructed with an ML definition—this ML definition:

```
datatype bool = true | false;
```

Similarly, the list type constructor is not primitive—it is predefined, but its ML definition is simply this:

```
datatype 'element list = nil |
:: of 'element * 'element list;
```

You can write your own datatype definitions in ML, defining types as simple as bool (which is really just an enumeration) or as complicated as polymorphic tree structures. Defining new ML types is the subject of this chapter. This is also the last chapter on ML, so its conclusion gives an overview of the parts of ML that weren't covered.