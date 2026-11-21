a new component:

```
ng generate component user-list
```

And let's replace our <app-user-item> tag with <app-user-list> in our app.component.html file:

code/first-app/angular-hello-world/src/app/app.component.html

```
<h1>
{{title}}
<app-hello-world></app-hello-world>
<app-user-list></app-user-list>
</h1>
```

In the same way we added a name property to our UserItemComponent, let's add a names property to this UserListComponent.

However, instead of storing only a single string, let's set the type of this property to an array of strings. An array is notated by the [] after the type, and the code looks like this:

code/first-app/angular-hello-world/src/app/user-list/user-list.component.ts

```
export class UserListComponent implements OnInit {
names: string[]];
constructor() {
this.names = ['Ari', 'Carlos', 'Felipe', 'Nate'];
}
ngOnInit() {
}
}
```

The first change to point out is the new string[] property on our UserListComponent class. This syntax means that names is typed as an Array of strings. Another way to write this would be Array<string>.