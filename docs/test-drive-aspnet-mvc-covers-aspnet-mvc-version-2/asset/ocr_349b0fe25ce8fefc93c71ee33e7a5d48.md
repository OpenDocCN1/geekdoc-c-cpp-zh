page 101. Also, the database schema is set to be upgraded on line 28 by calling Execute(bool generateSQLScript, bool performUpgradeOnDatabase).

Just as we want to ensure we create only one NHibernate session per web request, we also want to safely dispose them once the request is complete. The method Application_EndRequest() is called by ASP.NET after the request is completed. This is where we call NHibernateSessionStorage's DisposeCurrent() method to clean up this resource.

This is all the setup we need to have one NHibernate ISession per request. We can now move on to initializing our repositories and ISessions using an Inversion of Control (IoC) container.

# 9.2 Using Inversion of Control with the IControllerFactory

As your web application gets larger and more complex, there tends to be a lot more duplication of code. This can happen when you have a team of developers who aren't on the same page about how you do something like creating a repository. For example, the easiest way to create a new repository is to directly invoke the new keyword. Easiest isn't always the smartest. After a while, you'll catch yourself repeating this line of code over and over again.

One way to avoid this repetition is to create a RepositoryFactory class. The factory will give you a particular repository in a state that is configured and ready to use. Now all the configuration of the particular repository is in one place. So, the RepositoryFactory helps reduce the duplication and allows developers on teams to create objects in a consistent manner. They do have a downside, however. If repositories start to have their own dependencies on other objects, then you'll end up making the RepositoryFactory more complicated than it needs to be.

Luckily, these headaches of dependency and object creation can be solved by using an Inversion of Control container. An IoC container manages and resolves dependencies between objects. They also centralize object creation, similar to the RepositoryFactory, except they do this for all classes of objects in your application.

For our IoC container, we'll be using the open source Castle Windsor container. There are many IoC containers in the .NET space, other than