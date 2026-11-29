# Building Object Classes

After creating your entity definition, save your changes to the data model file. Select an entity in the column on the left and from the Xcode menu, choose Editor > Create NSManagedObject Subclass. Select your data model and the entity (or entities) you intend to manage. Save to your project folder, select the group you want to add the classes to, and click Create. Xcode generates class files from your entity description. Here is what the automatically generated Person class looks like:

```
@interface Person : NSManagedObject

@property (nonatomic, strong) NSString *section;
@property (nonatomic, strong) NSString *emailAddress;
@property (nonatomic, strong) NSString *gender;
@property (nonatomic, strong) NSString *givenName;
@property (nonatomic, strong) NSString *middleInitial;
@property (nonatomic, strong) NSString *occupation;
@property (nonatomic, strong) NSString *surname;

@end

@implementation Person

@dynamic section;
@dynamic emailAddress;
@dynamic gender;
@dynamic givenName;
@dynamic middleInitial;
@dynamic occupation;
@dynamic surname;

@end
```

Each attribute corresponds to a string property. When you use other attribute types, their properties correspond accordingly (for example, NSDate, NSNumber, NSData). If you were to add a one-to-many relationship, you’d see a set. The @dynamic directive creates property accessors at runtime.

# Creating Contexts

In Core Data, entities provide descriptions. Objects are actual class instances that you create from entity specifications. These instances all descend from the NSManagedObject class and represent entries in the database.

Core Data objects live within a managed object context. These contexts, which are instances of NSManagedObjectContext, each represent an object space within your application. This