NHibernate interceptors is to help with creating an audit trail for all your models. 14

That completes our introduction to NHibernate and how it's an essential tie-in to MVC. NHibernate gives you a way to store and retrieve models in a relational database without having to use SQL.

The other repositories and controllers in GetOrganized have been converted to use NHibernate and are available for download with the source code for this book. You can find the complete solution in the GetOrganizedFinal/ folder when you unzip it.

# Up Next

The marriage of repository and controller was made possible by MVC's IControllerFactory interface and the Castle Windsor container. We also know how to better leverage NHibernate's validation framework within MVC. If we run into trouble with performance, we can use NHProfiler to help highlight the problem.

To put the finishing touches on MVC applications in general, we're going to cover how to consume and publish web services. Next up, we'll create our own web service to allow Todos to be added by other applications and published to Blogger's web services.