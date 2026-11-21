```
13	NativeScriptModule,
14	NativeScriptFormsModule,
15	NativeScriptHttpModule,
16	NativeScriptRouterModule,
17	NativeScriptRouterModule.forRoot(routes)
18	],
19	declarations: [
20		AppComponent,
21		...navigatableComponents,
22	],
23	bootstrap: [AppComponent],
24	providers: []
25	}
26	export class AppModule {}
```

There is more setup in this file than what you'll find in the default. To save us some time we're importing the NativeScriptFormsModule, NativeScriptHttpModule, and NativeScriptRouterModule along with the routes and navigatableComponents variables that were defined in the previous file.

Each module is added to the imports array of the @NgModule block and the two page classes found in the navigatableComponents variable are added to the declarations array.

Even though the application doesn't do much at the moment, it is linked together and ready to go. Adding UI components and functionality will be explored later on.

Finally, we'll need to add a place for our pages to render via our routes. In our main app component in app/app.component.html, let's add the <page-router-outlet/> markup to tell Angular where to render our subroutes. Since we don't have any common views between views, can replace all of the content with this markup:

```
<page-router-outlet></page-router-outlet>
```

# Creating a Flickr Service for Obtaining Photos and Data

Flickr will be a critical part of this application. Instead of calling the Flickr API directly in each of the pages we wish to use it, the better approach would be to create an Angular service, also known as a provider.