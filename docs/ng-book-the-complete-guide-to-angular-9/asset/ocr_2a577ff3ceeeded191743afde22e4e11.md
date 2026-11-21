In our imports we haveRouterModule.forRoot(routes).RouterModule.forRoot(routes) is a function that will take our routes, configure the router, and return a list of dependencies like RouteRegistry, Location, and several other classes that are necessary to make routing work.

In our providers we have this:

```
{ provide: LocationStrategy, useClass: HashLocationStrategy }
```

Let's take an in depth look of what we want to achieve with this line.

# Routing Strategies

The way the Angular application parses and creates paths from and to route definitions is called location strategy.

In Angular 1 this is called routing modes instead

The default strategy is PathLocationStrategy, which is what we call HTML5 routing. While using this strategy, routes are represented by regular paths, like /home or /contact.

We can change the location strategy used for our application by binding the LocationStrategy class to a new, concrete strategy class.

Instead of using the default PathLocationStrategy we can also use the HashLocationStrategy.

The reason we're using the hash strategy as a default is because if we were using HTML5 routing, our URLs would end up being regular paths (that is, not using hash/anchor tags).

This way, the routes would work when you click a link and navigate on the client side, let's say from /about to /contact.