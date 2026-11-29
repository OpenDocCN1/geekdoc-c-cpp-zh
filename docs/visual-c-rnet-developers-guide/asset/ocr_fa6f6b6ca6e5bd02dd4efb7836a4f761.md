+   **ResultPropertyCollection** Enables you to examine the properties for a SearchResult object. You can count the number of properties, obtain a list of property values, obtain a list of property names, or extract the value of a single property.

+   **ResultPropertyValueCollection** Enables you to examine the property values for a SearchResult object. You can count the number of items in the collection and work with specific items. Methods enable you to perform specific tasks such as copying the collection to an array or determining if the collection contains a specific property.

+   **SchemaNameCollection** Contains a list of schema names that you can use with the SchemaFilter property of the DirectoryEntry object. You can count the number of items in the collection and work with specific items. Methods help you perform all of the usual collection tasks, including counting the number of items and working with a specific item. Other methods enable you to add, remove, insert, or copy permissions.

+   **SearchResult** Contains the results of using a DirectorySearcher object to look for specific Active Directory entries. The SearchResult object contains an entire Active Directory node, beginning with the location of the first object found.

+   **SearchResultCollection** Contains a collection of SearchResult objects. You can obtain a count of the of the SearchResult objects, obtain a handle to the IDirectorySearch::ExecuteSearch interface, work with a specific item, or obtain a list of properties used for the search. Methods enable you to perform specific tasks, such as copying the collection to an array or determining if the collection contains a specific SearchResult object.

+   **SortOption** Determines how Windows XP sorts the results of a search. You can sort both the search direction and search property.

As you can see, you can perform most tasks using managed code. In the few cases where you need to perform a task using the COM interfaces, you can obtain a copy of the object using built-in method calls (see DirectoryEntry as an example). Of course, several issues besides ease of access remain. One of the most important issues is thread safety—an important consideration in a distributed application. Generally, you'll find that public static class members are thread-safe, while instance members aren't. This limitation means you must use class members carefully and take steps to ensure method calls occur in a thread-safe manner.

# Writing a COM+ Application that Relies on Active Directory

This section provides you with one example of how to use Active Directory to track users on the road. We're going to create an application that allows a user to "punch the clock" while on the road.

On the server, we'll create a component that runs all of the time looking for requests from users on the road. When a user activates the application, the component will store the time values within Active Directory. In this way, a manager can keep track of how much time employees on the road are spending performing certain tasks that require a login to the system. This type of application has many uses; I've chosen to implement a simpler example of something that could provide a lot of value to a company. The following sections will help you design, build, and test both a client side application and a server side component.

# Creating the Component

The first thing we need to do to create this application is design a component that will receive input from the client application on the user's machine. This component will interact with Active Directory by looking for the user's name and then placing text in the user's "info" or Note entry. The user's Note entry appears on the Telephones tab of the User Properties dialog box.