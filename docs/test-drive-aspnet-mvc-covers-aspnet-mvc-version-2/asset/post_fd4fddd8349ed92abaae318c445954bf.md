
integrating our repository with a controller. This will make GetOrganized remember all of our todos whenever we shut down our web server. Away with static lists!

## Chapter 9
Integrating Repositories with Controllers

In the previous chapter, we built our first repository to access and modify the database. A repository on its own won't do anything unless it's tied back into MVC, though. This means getting the repository working with a controller. For GetOrganized, we'll take the TodoController and have it retrieve information directly from the TodoRepository. This will finally rid us of the static list Todo.ThingsToBeDone.

To do that, we'll use an open source product called the Castle Windsor container that will help create controllers with their respective repositories. That will leave us in a good place to begin test-driving controllers by mocking out the repositories.

Once we have repositories integrated with controllers, we can simplify the way we validate models. We'll apply NHibernate's built-in validation framework to our MVC models. This makes validations easier to read and implement.

Finally, we'll take a look at NHProfiler, a commercial NHibernate profiler that can help you easily identify performance problems with your usage of NHibernate. It's worth knowing the basics of a profiler like NHProfiler to help spot performance problems early on.

Some of the code in this chapter was adapted from the open source project Sharp-Architecture.1 Sharp-Architecture provides a highly testable architecture for an ASP.NET MVC application. Here it has helped with setting up the NHibernate session and handling the database transactions.

The first thing we need to do to integrate NHibernate into MVC is to get the NHibernate session going.

### 9.1 Fixing the NHibernate Session Inside MVC

For NHibernate to work with MVC, we'll need a place to store the NHibernate ISession. For this job, we'll create a class called NHibernateSessionStorage located in the Persistence in the Web project right next to the NHibernateConfiguration class. It will be responsible for retrieving and opening the NHibernate ISession in the HttpContext for every web request that comes in.

```
public class NHibernateSessionStorage
{
    private const string CURRENT_SESSION_KEY =
        "nhibernate.current_session";

    public static ISession RetrieveSession()
    {
        HttpContext context = HttpContext.Current;
        if (!context.Items.Contains(CURRENT_SESSION_KEY))
            var session = context.Items[CURRENT_SESSION_KEY] as ISession;
        return session;
    }

    private static void OpenCurrent()
    {
        ISession session = NHibernateConfiguration.CreateAndOpenSession();
        HttpContext context = HttpContext.Current;
        context.Items[CURRENT_SESSION_KEY] = session;
    }

    public static void DisposeCurrent()
    {
        if (!HttpContext.Current.Items.Contains(CURRENT_SESSION_KEY))
            return;
        ISession session = RetrieveSession();
        if (session != null && session.IsOpen)
            session.Close();
        HttpContext context = HttpContext.Current;
        context.Items.Remove(CURRENT_SESSION_KEY);
    }
}
```

The public method RetrieveSession() returns an NHibernate ISession. On line 8, we obtain the current HttpContext, which is used as the storage device. We then check to see whether an ISession exists in the collection of items under the key CURRENT_SESSION_KEY. This makes the method RetrieveSession() safe to call multiple times by either opening a new ISession on line 14 or returning the one that has already been opened for this web request. If the request has no ISession, then OpenSession() is called and asks NHibernateConfiguration to create a new one. It then stores the ISession back into the HttpContext.

The other public method, DisposeCurrent(), closes and releases the NHibernate ISession from the HttpContext. On line 24, we make sure that an ISession exists in the HttpContext, because only requests that use NHibernate will have one. If there is no ISession, then we don't want to call RetrieveSession(), because that opens a new one.

Now we'll put the NHibernateSessionStorage and NHibernateConfiguration to work. We'll need to modify Global.asax.cs to initialize NHibernate and make sure every web request has an ISession. Also, Global.asax.cs will be responsible for safely disposing of the NHibernate ISession once the web request is finished.

```
public class MvcApplication : HttpApplication
{
    private readonly object lockObject = new object();
    private bool wasNHibernateInitialized;

    private void Application_BeginRequest(object sender, EventArgs e)
    {
        InitializeNHibernate();
    }

    private void Application_EndRequest(object sender, EventArgs e)
    {
        NHibernateSessionStorage.DisposeCurrent();
    }

    private void InitializeNHibernate()
    {
        if (!wasNHibernateInitialized)
        {
            lock (lockObject)
            {
                if (!wasNHibernateInitialized)
                {
                    NHibernateConfiguration.Init(
                        MsSqlConfiguration.MsSql2005.
                        ConnectionString(builder => builder.
                            FromConnectionStringWithKey("ApplicationServices")),
                        UpdateDatabase());
                    wasNHibernateInitialized = true;
                }
            }
        }
    }
}
}
}
}
private Action<Configuration> UpdateDatabase()
{
    return config => new SchemaUpdate(config).Execute(false, true);
}
}
```

Every web request that comes into MVC triggers the method Application_BeginRequest(). Alternatively, you can create an HttpModule that runs the same code and wire it up in Web.config. Here we'll just modify the ASP.NET life-cycle events directly in Global.asax.cs for ease of readability.

Application_BeginRequest() checks to see whether NHibernate has been initialized. It never calls RetrieveSession() as you might expect. This is because there might be some controllers that don't require database connectivity and therefore never use a session. Instead, an ISession is retrieved only when a repository needs one. This will be covered a little later in Section 9.2, Using Factory Methods in Castle Windsor to Retrieve Sessions, on page 196.

The private method InitializeNHibernate() calls NHibernateConfiguration in a thread-safe way. It uses the two private members, lockObject and wasNHibernateInitialized, to ensure thread safety. On line 18, we quickly check to see whether NHibernate has been initialized already, since we want to do this only once. Next on line 20, we use the keyword lock to instruct the program to get an exclusive lock on lockObject. This prevents any other thread (incoming web request) from running the rest of this code while the current thread does. To be extra safe, we'll do a second check on the wasNHibernateInitialized on line 22 to make sure that milliseconds before we got the lock another thread didn't already initialize the NHibernate.

Once we're sure about the first thread to initialize NHibernate, we call NHibernateConfiguration to do the job. We pass it the connection string from the Web.Config on line 27. This is the same connection string we set in Section 5.2, Set Up SQL Server for the Membership Provider, on page 101. Also, the database schema is set to be upgraded on line 28 by calling Execute(bool generateSQLScript, bool performUpgradeOnDatabase).

Just as we want to ensure we create only one NHibernate session per web request, we also want to safely dispose them once the request is complete. The method Application_EndRequest() is called by ASP.NET after the request is completed. This is where we call NHibernateSessionStorage's DisposeCurrent() method to clean up this resource.

This is all the setup we need to have one NHibernate ISession per request. We can now move on to initializing our repositories and ISessions using an Inversion of Control (IoC) container.

### 9.2 Using Inversion of Control with the IControllerFactory

As your web application gets larger and more complex, there tends to be a lot more duplication of code. This can happen when you have a team of developers who aren't on the same page about how you do something like creating a repository. For example, the easiest way to create a new repository is to directly invoke the new keyword. Easiest isn't always the smartest. After a while, you'll catch yourself repeating this line of code over and over again.

One way to avoid this repetition is to create a RepositoryFactory class. The factory will give you a particular repository in a state that is configured and ready to use. Now all the configuration of the particular repository is in one place. So, the RepositoryFactory helps reduce the duplication and allows developers on teams to create objects in a consistent manner. They do have a downside, however. If repositories start to have their own dependencies on other objects, then you'll end up making the RepositoryFactory more complicated than it needs to be.

Luckily, these headaches of dependency and object creation can be solved by using an Inversion of Control container. An IoC container manages and resolves dependencies between objects. They also centralize object creation, similar to the RepositoryFactory, except they do this for all classes of objects in your application.

For our IoC container, we'll be using the open source Castle Windsor container. There are many IoC containers in the .NET space, other than
