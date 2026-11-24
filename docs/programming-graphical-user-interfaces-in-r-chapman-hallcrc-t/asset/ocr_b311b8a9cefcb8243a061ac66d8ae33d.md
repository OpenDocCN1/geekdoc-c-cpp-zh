![](bbox=[0.26, 0.08, 0.77, 0.16])

Figure 4.9: Observable and observer classes and their basic methods. An observable object may have many observers, which are notified through their update method when a change is made.

are similar to the properties that we will see later in the GTK+ and Qt libraries. We use the properties function to create an “observable” property and connect, from objectSignals, to add an observer. When the property is changed, any observers are notified.

The data in our workspace model keeps track of the objects in the workspace by name and records a digest of each variable. The digest allows us to see whether objects have been updated, not just renamed. As notifying views can be potentially expensive, we will notify only on a change.

```
library(objectProperties)
require(digest)
WSModel <- setRefClass("WSModel",
    fields = c(
        properties = list(list(ws_objects = "character")),
        ws_objects_digests = "character"
    )
)
```

For the task at hand, we do not really have a set method. Rather, we define a refresh method to synchronize the workspace with our model object. When the property ws_objects is set, the objectProperties and objectSignals packages takes care of notifying any registered observers. This model needs to track changes in the underlying workspace. This can be done calling the refresh method in periodic intervals, through a taskCallback, or by user request. In the definitions below, we call a helper function to list the objects in the global environment and produce a digest of each.

```
WSModel$methods(
    .get_objects_digests = function() {
        "Helper function to return list with names, digests"
        items <- ls(envir = .GlobalEnv)
        objects <- mget(items, .GlobalEnv)
        trim <- !sapply(objects, is, class2 = "refClass")
        list(items[trim],
            sapply(objects[trim], digest))
    },
)
```