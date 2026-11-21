```
@NgModule({
  declarations: [ RoutesDemoApp ],
  imports: [
    BrowserModule,
    RouterModule.forRoot(routes) // <-- routes
  ],
  bootstrap: [ RoutesDemoApp ],
  providers: [
    { provide: LocationStrategy, useClass: HashLocationStrategy },
    { provide: APP_BASE_HREF, useValue: '/' } // <--- this right here
  ]
})
```

Putting { provide: APP_BASE_HREF, useValue: '/' } in the providers is the equivalent of using <base href="/" /> on our application HTML header.

When deploying to production we can also set the value of the base-href by using the --base-href command-line option

# Creating the Components

Before we get to the main app component, let's create 3 simple components, one for each of the routes.

# HomeComponent

The HomeComponent will just have an h1 tag that says “Welcome!”. Here’s the full code for our HomeComponent: