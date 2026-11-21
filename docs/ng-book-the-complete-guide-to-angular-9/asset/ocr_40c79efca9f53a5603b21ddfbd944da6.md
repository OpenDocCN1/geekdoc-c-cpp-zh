+   - path specifies the URL this route will handle
+   - component is what ties a given route path to a component that will handle the route
+   - the optional redirectTo is used to redirect a given path to an existing route

We'll dive into the details of each route in this chapter, but at a high-level, the goal of routes is to specify which component will handle a given path.

# Redirections

When we use redirectTo on a route definition, it will tell the router that when we visit the path of the route, we want the browser to be redirected to another route.

In our sample code above, if we visit the root path at http://localhost:4200/#61, we'll be redirected to the route home.

Another example is the contactus route:

```
code/routes/routing/src/app.module.ts
{ path: 'contactus', redirectTo: 'contact' },
```

In this case, if we visit the URL http://localhost:4200/#/contactus62, we'll see that the browser redirects to /contact.

Sample Code The complete code for the examples in this section can be found in the routes/routing folder of the sample code. That folder contains a README.md, which gives instructions for building and running the project.

There are many different imports required for routing and we don't list every single one in every example code below. However we do list the filename and line number from which almost every example is taken from. If you're having trouble figuring out how to import a particular class, open up the code using your editor to see the entire code listing.

Try running the code while reading this section and feel free play around to get a deeper insight about how it all works.