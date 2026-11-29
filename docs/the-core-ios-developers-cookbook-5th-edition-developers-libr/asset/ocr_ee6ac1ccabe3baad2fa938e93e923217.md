chapter uses a single object context, although more complex implementations may be required in your own app, primarily to support multithreaded Core Data access.

In this single-object context example, you establish your context as you start up your application and use that context for all object fetch requests from the stored data. The context story begins by loading any models you have created from the application bundle. You do not need to specify any names:

```
// Init the model
NSManagedObjectModel *managedObjectModel =
    [NSManagedObjectModel mergedModelFromBundles:nil];
```

Next, create a store coordinator and connect it to a file (a store) in the app sandbox. The coordinator manages the relationship between the managed object model in your application and a local file. You provide a file URL that specifies where to save the data. This snippet uses NSSQLiteStoreType, which creates a file using the standard SQLite binary format:

```
// Create the store coordinator
NSPersistentStoreCoordinator *persistentStoreCoordinator =
    [[NSPersistentStoreCoordinator alloc]
    initWithManagedObjectModel:managedObjectModel];
```

```
// Connect to the data store (on disk)
NSURL *url = [NSURL fileURLWithPath:dataPath];
if (![persistentStoreCoordinator
    addPersistentStoreWithType:NSSQLiteStoreType
    configuration:nil URL:url options:nil error:&error])
{
    NSLog(@"Error creating persistent store coordinator: %@",
        error.localizedFailureReason);
    return;
}
```

Finally, you create the actual context and set a property to the coordinator you just created:

```
// Create a context and assign to the context property
_context = [[NSManagedObjectContext alloc] init];
_context.persistentStoreCoordinator = persistentStoreCoordinator;
```

# Adding Data

The NSManagedObjectDescription class enables you to insert new objects into your context. This lets you add new data entries to populate your file. Provide an entity name and the context you’re working with:

```
// Create new object
- (NSManagedObject *)newObject
{
```