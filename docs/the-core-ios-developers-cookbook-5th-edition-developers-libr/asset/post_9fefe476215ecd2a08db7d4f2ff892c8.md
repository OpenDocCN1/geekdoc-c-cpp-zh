
## Setting Up the Fetch Request

A fetch request describes how you want to search through data. This process starts by retrieving an entity description for a given entity name. For the Person entity, that name is @"Person". The description specifies what kinds of data you want to search for.

Create a new fetch request, initializing it with the entity description you just retrieved and a batch size. A 0 batch size corresponds to an indefinite request. If you want to limit the number of returned results, set the batch size to a positive number.

Each request must contain at least one sort descriptor. This method sorts in ascending order (ascending:YES), using a sort key. As with the entity name, the sort key is a string (for example, @"surname"). Set the fetch request’s sortDescriptors property with an array of descriptors.

Fetch requests use optional predicates to narrow the results to items that match certain rules. When callers supply the appropriate searchString and attribute parameters, this method creates a predicate of the form attribute contains[cd] searchString.

This form creates a non-case-sensitive text match; the [cd] after contains refers to non-case-sensitive and non-diacritic-sensitive matching. Diacritics are small marks that accompany a letter, such as the dots of an umlaut ( ¨ ) or the tilde ( ~ ) above a Spanish n.

The %@ format includes an item directly in the predicate, such as the search string used here. The %f format specifies an entity attribute. If you fail to use it, the predicate ’surname’ contains [cd] ’u’ will always return true because the second letter in surname is u. Use %K to match the property, not the name of the property.

For more complex queries, you could assign a compound predicate. Compound predicates allow you to combine simple predicates using standard logical operations such as AND, OR, and NOT. The NSCompoundPredicate class builds compound predicates out of component predicates. You can also skip the compound predicate class and include AND, OR, and NOT notation directly in simple NSPredicate text.

**Note** Predicates provide a powerful mechanism to filter and search data. Apple’s Predicate Programming Guide provides an exhaustive review of creating and using predicates. See https://developer.apple.com/library/ios/DOCUMENTATION/Cocoa/Conceptual/Predicates/predicates.html.

## Performing the Fetch

Create a new fetched results controller for each query. Initialize it with the fetch request, the context, and the section name key path. You can always use @"section" and make sure to define a section attribute for the objects; often, the needs are not complex.

The controller also uses a cache name parameter. Caching reduces overhead associated with producing data that's structured with sections and indexes. Multiple fetch requests are ignored when the data has not changed, minimizing the cost associated with fetch requests over the lifetime of an application. The name used for the cache is arbitrary. Either use nil to prevent caching or supply a name in the form of a string. This method uses nil to avoid errors related to mutating a fetch request.

Finally, perform the fetch. If it is successful, the method returns true. If not, it updates the error that you pass by reference, so you can see why the fetch failed.

The fetch is synchronous. When this method returns, you can use the array of objects in the fetched results controller's fetchedObjects property right away. Here's an example of using this method to fetch data, where the request searches for surnames matching a text field's string and lists the matching data in a text view:

```
- (void)list
{
    if ([textField.text length] == 0) return;

    [dataHelper fetchItemsMatching:textField.text
        forAttribute:@"surname" sorting:@"surname"];
    NSMutableString *string = [NSMutableString string];
    for (Person *person in dataHelper.fetchedResultsController.fetchedObjects)
    {
        NSString *entry = [NSString stringWithFormat: @"%@, %@\n",
            person.surname, person.givenName,
            person.middleInitial, person.occupation];
        [string appendString:entry];
    }
    textView.text = string;
}
```

## Removing Objects

Removing objects from a flat database is straightforward: Just tell the context to delete an object and save the results. Here are two methods that delete either one object or all objects from a database:

```
// Delete one object
// (BOOL)deleteObject:(NSManagedObject *)object
{
    [self fetchData];

    if ([_fetchedResultsController.fetchedObjects count] == 0) return NO;
    [context deleteObject:object];

    return [self save];
}
```

```
// Delete all objects
- (BOOL)clearData
{
    [self fetchData];
    if (![fetchedResultsController.fetchedObjects.count]) return YES;
    for (NSManagedObject *entry in
        _fetchedResultsController.fetchedObjects)
        [_context deleteObject:entry];
    return [self save];
}
```

Working with relationships can prove slightly more difficult than simply removing objects. Core Data ensures internal consistency before writing data out, and it throws an error if it cannot. Some models that use cross-references get complicated. In some data models, you must clear lingering references before the object can safely be removed from the persistent store. If you don’t clear the references, objects may point to deleted items and unexpected failure cases.

To avoid this problem, set Core Data delete rules in the data model inspector. Delete rules control how an object responds to an attempted delete. You can Deny delete requests to ensure that a relationship has no connection before allowing object deletion. Nullify resets inverse relationships before deleting an object. Cascade deletes an object plus all its relationships, for example, you could delete an entire department (including its members) all at once with a cascade. No Action ensures that the objects pointed to by a relationship remain unaffected, even if those objects point back to the item that is about to be deleted.

Xcode issues warnings when it detects nonreciprocal relationships. Avoid unbalanced relationships to simplify your code and provide better internal consistency. If you cannot avoid non-reciprocal items, you need to take them into account when you create your delete methods.

## Recipe: Using Core Data for a Table Data Source

Core Data on iOS works closely with table views. The NSFetchedResultsController class includes features that simplify the integration of Core Data objects with table data sources. As you can see in the following subsections, many of the fetched results class’s properties and methods are designed from the ground up for table support.

### Index Path Access

The fetched results class offers object-index path integration in two directions. You can recover objects from a fetched object array using index paths by calling objectAtIndexPath:. You can query for the index path associated with a fetched object by calling indexPathForObject:. These two methods work with both sectioned tables and tables that are flat—that is, that use only a single section for all their data.

### Section Key Path

The sectionNameKeyPath property links a managed object attribute to section names. This property helps determine which section each managed object belongs to. You can set this property directly at any time, or you can initialize it when you set up your fetched results controller.

Recipe 12-1 uses an attribute named section to distinguish sections, although you can use any attribute name for this key path. For this example, this attribute is set to the first character of each object name to assign a managed object to a section. Set the key path to nil to produce a flat table without sections.

### Section Groups

Recover section subgroups with the controller's sections property. This property returns a collection of sections, each of which stores the managed objects whose section attribute maps to the same letter.

Each returned section implements the NSFetchedResultsSectionInfo protocol. This protocol ensures that sections can report their objects and numberOfObjects, their name, and an indexTitle—that is, the title that appears on the quick reference index optionally shown above and at the right of the table.

### Index Titles

The fetched results controller's sectionIndexTitles property generates a list of section titles from the sections within the fetched data. For Recipe 12-1, that array includes single-letter titles. The default implementation uses the value of each section key to return a list of all known sections.

Two further instance methods, sectionIndexTitleForSectionName: and sectionForSectionIndexTitle:atIndex:, provide section title lookup features. The first returns a title for a section name. The second looks up a section via its title. Override these to use section titles that do not match the data stored in the section name key.

### Table Readiness

As the properties and methods you've learned about reveal, fetched results instances are table-ready. Recipe 12-1 presents all the standard table methods, adapted to Core Data fetched results. As you can see, each method used for creating and managing sections is tiny. The built-in Core Data access features reduce these methods to one or two lines each. That's because all the work in creating and accessing the sections is handed over directly to Core Data. The call that initializes each fetched data request specifies what data attribute to use for the sections. Core Data then takes over and performs the rest of the work.

Figure 12-2 shows the interface that Recipe 12-1 builds. It offers a full-featured table, complete with section headers and a floating index.
