
This chapter uses a single object context, although more complex implementations may be required in your own app, primarily to support multithreaded Core Data access.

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

## Adding Data

The NSEntityDescription class enables you to insert new objects into your context. This lets you add new data entries to populate your file. Provide an entity name and the context you’re working with:

```
// Create new object
- (NSManagedObject *)newObject
{
    NSManagedObject *object = [NSEntityDescription
        insertNewObjectForEntityForName:entityName
        inManagedObjectContext:_context];

    return object;
}
```

The request returns a new managed object for you to work with. After you receive the new managed object, you customize it however you like and then save the context:

```
// Save
- (BOOL)save {
    NSError __autoreleasing *error;
    BOOL success = [_context save:&error];
    if (!success) {
        NSLog(@"Error saving context: %@", error.localizedFailureReason);
    }
    return success;
}
```

A typical call pattern goes like this: Create one or more new objects, set their properties, and save. You could use the above methods to insert a new Person entity in the database as follows:

```
Person *person = (Person *)[dataHelper newObject];
person.givenname = @"Chris";
person.surname = @"Zahn";
person.section = [person.surname substringToIndex:1];
person.occupation = @"Editor";
[dataHelper save];
```

Notice that the section property here derives from the surname. In nearly every basic iOS application, you'll want to add a section property to allow Core Data to group entries together by some common connection. The property name does not matter; you pass it as an argument. section is easy to recognize and remember. Advanced users will write a method to provide their grouping criteria instead of hard-coding it as this example does.

This snippet creates a group-by-surname-initial approach. When you want to group by some other property, either iterate through your data to update the property you use for sections or supply a different attribute to your fetch request. This flexibility makes it easy to change from grouping by last initial to grouping by occupation. A section later in this chapter discusses fetch requests and querying your Core Data store.

Don't confuse iOS sections (used for table views and collection views) with sorting, which is another concept you encounter with Core Data. Sections specify groupings within your object collection. Sorting controls how items are ordered within each section.

## Examining the Data File

If you run the preceding code in the simulator, you can easily inspect the SQLite file that Core Data creates. Navigate to the simulator folder (~/Library/Application Support/iPhone Simulator/Applications, where Firmware is the current firmware release; for example, 7.0) and then into the folder for the application itself.

Stored in the Documents folder (depending on the URL used to create the persistent store), an SQLite file contains the database representation you’ve created. The command-line sqlite3 utility enables you to inspect the contents by performing a .dump operation:

```
$ sqlite3 Person.sqlite
SQLite version 3.7.13 2012-07-17 17:46:21
Enter ".help" for instructions
Enter SQL statements terminated with a ";"
sqlite> .dump
PRAGMA foreign_keys=OFF;
BEGIN TRANSACTION;
CREATE TABLE Z_PERSON ( Z_PK INTEGER PRIMARY KEY, Z_ENT INTEGER, Z_OPT INTEGER,
ZNAMELADDRESS VARCHAR, ZZONDER VARCHAR, ZGIVENNAMES VARCHAR, ZMIDDLEINITIAL VARCHAR,
ZOCCUPATION VARCHAR, ZSECTION VARCHAR, ZSURNAME VARCHAR );
INSERT INTO "Z_PERSON" VALUES(1,1,1,'Christopher','Robinson','frobinson@fooamail.com','','male','Christopher','L','Home','care aides','C','Robinson','Christopher');
INSERT INTO "Z_PERSON" VALUES(2,1,1,'Nicholas','JuaanGrant@spambob.com','','male','Nicholas','J','Steadicam operator','','N','Grant','');
INSERT INTO "Z_PERSON" VALUES(3,1,1,'Joseph','Treeces@spambob.com','','male','Joseph','J','','She machine operator','J','','Treeces');
INSERT INTO "Z_PERSON" VALUES(4,1,1,'Helen','Shaffer@dodgt.com','','female','Helen','E','','Coin vending and amusement machine servicer','','','Shaffer');
CREATE TABLE Z_METADATA (Z_ENT INTEGER PRIMARY KEY, Z_NAME VARCHAR, Z_SUPER INTEGER,
Z_MAX INTEGER);
INSERT INTO "Z_PRIMARYKEY" VALUES(1,'Person',0,3000);
CREATE TABLE Z_METADATA (Z_VERSION INTEGER PRIMARY KEY, Z_UUID VARCHAR(255), Z_PLIST
BLOB);
INSERT INTO "Z_METADATA" VALUES(1,'5B5B282B-1464-4CBB-BCBA-92778817A04','X6720C669374303D601020304050607090A0B0D0F501B8A53574F72654D68646
56C6657273696E6849656678476696696572735101484530505723697347656836547261605776
726565657273696E6850194853537467625646D6465C566572369684817681365753845353746
F7265547970655F10125F85314574656616375756D4056576565C5F102C52048533746F7265466565C
5665723696E68461736865365657273696845A1015019D1A0B0C565650572369684F102D0261538
54795061A6D904848BC3DFEC486199DCD1540A071C87F899EA565351469746551321003081536
5672793868899BC6C59F0F200000000000101000000000010000000000000000000000000000
0004F');
COMMIT;
sqlite> .quit
```

Here you see several SQL table definitions that store the information for each object plus the insert commands used to store the instances built in your code. Although you are thoroughly cautioned against directly manipulating the Core Data store with sqlite, it offers a valuable insight into what’s going on under the Core Data hood.

## Querying the Database

Retrieve objects from the database by performing fetch requests. A fetch request describes your search criteria for selecting objects. It’s passed through to Core Data and used to initialize a results object that contains an array of fetched objects that meet those criteria. Here is a sample fetch method that saves the resulting fetched results to a local instance variable (_fetchedResultsController) associated with a helper class property:

```
- (void)fetchItemsMatching:(NSString *)searchString
    forAttribute:(NSString *)attribute
    sortingBy:(NSString *)sortAttribute
{
    // Build an entity description
    NSEntityDescription *entity = [NSEntityDescription
        entityForName:entityName inManagedObjectContext:context];
    // Init a fetch request
    NSFetchRequest *fetchRequest = [[NSFetchRequest alloc] init];
    fetchRequest.entity = entity;
    [fetchRequest setFetchBatchSize:0];
    // Apply an ascending sort for the items
    NSSortDescriptor *sortDescriptor = sortAttribute ?
        [[NSSortDescriptor alloc] initWithKey:sortAttribute ascending:YES] :
        [NSSortDescriptor defaultSortDescriptor];
    NSArray *descriptors = @[sortDescriptor];
    fetchRequest.sortDescriptors = descriptors;
    // Optional setup predicate
    if (searchString && attribute) fetchRequest.predicate =
        [NSPredicate predicateWithFormat:@"%K contains[cd] %@",
            attribute, searchString];
    // Perform the fetch
    NSError __autoreleasing *error;
    _fetchedResultsController = [[NSFetchedResultsController alloc]
        initWithFetchRequest:fetchRequest managedObjectContext:context
        sectionNameKeyPath:@"section" cacheName:nil];
    if (![fetchedResultsController performFetch:&error])
        NSLog(@"Error fetching data: %@", error.localizedFailureReason);
}
```
