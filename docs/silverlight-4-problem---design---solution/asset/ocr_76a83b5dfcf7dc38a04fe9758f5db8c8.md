At this point, you'll have the required JournalComment entity defined and the DomainService you are about to create will use this entity. Figure 9-8 shows the updated LINQ to SQL file that you should be left with when you are finished with this step.

![](bbox=[0.76, 0.1, 0.94, 0.23])

# ## Business Logic

With the database table and data access layer complete, it's time to move on to the business logic once again. The bulk of the work in the remaining part of this chapter is spent in the business logic layer and the code behind. The user interface requires a new DomainService class in order to support both the display and creation of public journal comments by following these steps:

+   1. Add a new DomainService to the ASP.NET project.
+   2. Call this one JournalService.
+   3. Select the newly created JournalDataContext and the JournalComment entity.
+   4. You also need to check the Enable editing and Generate associated classes for metadata options.

When visitors arrive at a particular public journal page, note that certain information will not be available at the user interface layer. For example, even though all the public journal settings are easily retrieved using the WebContext.Current.User object under normal circumstances, they are not available to anonymous users that have not logged into FitnessTrackerPlus. The public journal page needs to access these settings in order to determine what data, if any, to make available to the visitor. For security purposes, you don't really want to simply return the UserInformation object containing the full users Profile because it also includes things such as e-mail address, password, and other user-specific settings. The public journal page does not need any of this information, so rather than return the entire UserInformation object, you need an alternate solution.

In most cases, when you use WCF RIA Services you will return a collection of Entity classes that are defined using the Entity Framework or LINQ to SQL, but in this case, you want to return just a custom object that contains only a handful of fields and that was not generated using the LINQ to SQL code generator. As you saw in the previous chapter, when using WCF RIA Services, you are not strictly limited to returning predefined entities; you can also return simple POCO objects with just a few additional lines of code. In this case, you just want an object that contains the user_id and the public journal settings; so in the JournalService.cs file you should create a new class called publicJournalSettings. Once you add the required properties, you should do the following to ensure that the custom class is exposed:

+   - Add the [EnableClientAccess()] attribute directly above the class declaration.
+   - Select one of the properties as the unique key for the entity. In this case, that is the user_name property.