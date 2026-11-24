The following code snippet shows the typical call that is performed under the hood when the Item set accessor is used:

```
Insert(key, value, null, Cache.NoAbsoluteExpiration,
Cache.NoSlidingExpiration, CacheItemPriority.Normal, null);
```

If you use the Add method to insert an item whose key matches that of an existing item, no exception is raised, nothing happens, and the method returns null.

# Removing Items from the Cache

All items marked with an expiration policy, or a dependency, are automatically removed from the cache when something happens in the system to invalidate them. To programmatically remove an item, on the other hand, you resort to the Remove method. Note that this method removes any item, including those marked with the highest level of priority (NotRemovable).

The following code snippet shows how to call the Remove method:

```
var oldValue = Cache.Remove("MyItem");
```

Normally, the method returns the value just removed from the cache. However, if the specified key is not found, the method fails and null is returned, but no exception is ever raised.

When items with an associated callback function are removed from the cache, a value from the CacheItemRemovedReason enumeration is passed on to the function to justify the operation. The enumeration includes the values listed on Table 18-3.

| Reason | Description |
|---|---|
| DependencyChanged | Removed because the associated dependency changed. |
| Expired | Removed because expired. |
| Removed | Programmatically removed from the cache using Remove. Notice that a Remove event might also be fired if an existing item is replaced either through Insert or the Item property. |
| Underused | Removed by the system to free memory. |

If the item being removed is associated with a callback, the function is executed immediately after having removed the item.

Note that the CacheItemUpdateReason enumeration contains only the first two items of Table 18-3. Curiously, however, the actual numeric values behind the members in the enumeration don't match.