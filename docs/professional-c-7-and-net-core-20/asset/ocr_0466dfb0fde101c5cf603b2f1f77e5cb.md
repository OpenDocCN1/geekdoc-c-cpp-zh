![](bbox=[0.153, 0.083, 0.933, 0.412])

FIGURE 36-7

# # APP SERVICES

Another way to share data between your apps is by using app services. You can compare _app services_ to calling into web services, but the service is local on the user's system. Multiple apps can access the same service, which is how you can share information between apps. An important difference between app services and web services is that the user doesn't need to interact using this feature; it can all be done from the app.

The sample app AppServices uses a service to cache Book objects. Calling the service, the list of Book objects can be retrieved, and new Book objects can be added to the service.

The app consists of multiple projects:

+   > One .NET Standard Library (BooksCacheModel) defines the model of this app—the Book class. For an easy transfer of data, extension methods are offered to convert Book objects to JSON and the other way around. This library is used from all the other projects.
+   > The second project (BooksCacheService) is a Windows Runtime component that defines the book service itself. Such a service needs to run in the background; thus, a background task is implemented.
+   > The background task needs to be registered in the system. This project is a Windows app: BooksCacheProvider:
+   > The client application calling the app service is a Windows app: BooksCacheClient.

Let's get into these parts.