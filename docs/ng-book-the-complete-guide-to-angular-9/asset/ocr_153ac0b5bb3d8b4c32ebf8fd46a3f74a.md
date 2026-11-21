+   1. import the LoggedInGuard
+   2. Use the LoggedInGuard in a route configuration
+   3. Include LoggedInGuard in the list of providers (so that it can be injected)

We do all of these steps in our app.module.ts.

We import the LoggedInGuard:

```
code/routes/routing/src/app/app.module.ts

23 import { AUTH_PROVIDERS } from './auth.service';
24 import { LoggedInGuard } from './logged-in.guard';
```

We add canActivate with our guard to the protected route:

```
code/routes/routing/src/app/app.module.ts

26 const routes: Routes = [
27   // basic routes
28   { path: '', redirectTo: 'home', pathMatch: 'full' },
29   { path: 'home', component: HomeComponent },
30   { path: 'about', component: AboutComponent },
31   { path: 'contact', component: ContactComponent },
32   { path: 'contactus', redirectTo: 'contact' },
33
34   // authentication demo
35   { path: 'login', component: LoginComponent },
36
37   { path: 'protected',
38   component: ProtectedComponent,
39   canActivate: [ LoggedInGuard ]
40   },
41
42   // nested
43   { path: 'products',
44   component: ProductsComponent,
45   children: childRoutes
46   }
47
48 ];
```

We add LoggedInGuard to our list of providers: