```
ng generate component user-item
```

Remember that in order to see a component we've created, we need to add it to a template.

Let's add our app-user-item tag to app.component.html so that we can see our changes as we make them. Modify app.component.html to look like this:

```
<h1>
  {{title}}
</h1>
<app-hello-world></app-hello-world>
<app-user-item></app-user-item>
</h1>
```

Then refresh the page and confirm that you see the user-item works! text on the page.

We want our UserItemComponent to show the name of a particular user .

Let's introduce name as a new property of our component. By having a name property, we will be able to reuse this component for different users (but keep the same markup, logic, and styles).

In order to add a name, we'll introduce a property on the UserItemComponent class to declare it has a local variable named name.

```
export class UserItemComponent implements OnInit {
  name: string; // <-- added name property
  constructor() {
    this.name = 'Felipe'; // set the name
  }
  ngOnInit() {
  }
}
```

Notice that we've changed two things :