```
code/routes/routing/src/app/products/products.module.ts

export const routes: Routes = [
  { path: '', redirectTo: 'main', pathMatch: 'full' },
  { path: 'main', component: MainComponent },
  { path: 'more-info', component: MoreInfoComponent },
  { path: ':id', component: ProductComponent },
];
```

Notice here that we have an empty path on the first object. We do this so that when we visit /products, we'll be redirected to the main route.

The other route we need to look at is :id. In this case, when the user visits something that doesn't match any other route, it will fallback to this route. Everything that is passed after / will be extracted to a parameter of the route, called id.

Now on the component template, we'll have a link to each of those static child routes:

```
code/routes/routing/src/app/products/products.component.html

<div class="navLinks">
  <a [routerLink]="['./main']">Main</a> |
  <a [routerLink]="['./more-info']">More Info</a> |
```

You can see that the route links are all in the format ['./main'], with a preceding ./ . This indicates that you want to navigate the Main route relative to the current route context.

You could also declare the routes with the ['products', 'main'] notation. The downside is that by doing it this way, the child route is aware of the parent route and if you were to move this component around or reuse it, you would have to rewrite your route links.

After the links, we'll add an input where the user will be able to enter a product id, along with a button to navigate to it, and lastly add our router-outlet: