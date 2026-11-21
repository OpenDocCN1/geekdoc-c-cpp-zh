
code/first-app/angular-hello-world/src/app/user-item/user-item.component.html

```
<p>
Hello {{ name }}
</p>
```

On the template notice that we added a new syntax: {{ name }}. The brackets are called template tags (or sometimes mustache tags).

Whatever is between the template tags will be expanded as an expression. Here, because the template is bound to our Component, the name will expand to the value of this.name i.e. 'Felipe'.

## Try It Out

After making these changes reload the page and the page should display Hello Felipe

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_51_0.png)

Application with Data

## Working With Arrays

Now we are able to say “Hello” to a single name, but what if we want to say “Hello” to a collection of names?

In Angular we can iterate over a list of objects in our template using the syntax *ngFor. The idea is that we want to repeat the same markup for a collection of objects.

> If you’ve worked with AngularJS 1.X before, you’ve probably used the ng-repeat directive. NgFor works much the same way.

Let’s create a new component that will render a list of users. We start by generating a new component:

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
names: string[];
constructor() {
this.names = ['Ari', 'Carlos', 'Felipe', 'Nate'];
}
ngOnInit() {
}
}
```

The first change to point out is the new string[] property on our UserListComponent class. This syntax means that names is typed as an Array of strings. Another way to write this would be Array<string>.

We changed our constructor to set the value of this.names to ['Ari', 'Carlos', 'Felipe', 'Nate'].

Now we can update our template to render this list of names. To do this, we will use *ngFor, which will

- iterate over a list of items and
- generate a new tag for each one.

Here's what our new template will look like:

code/first-app/angular-hello-world/src/app/user-list/user-list.component.html

```
<ul>
  <li *ngFor="let name of names">Hello {{ name }}</li>
</ul>
```

We updated the template with one ul and one li with a new *ngFor="let name of names" attribute. The * character and let syntax can be a little overwhelming at first, so let's break it down:

The *ngFor syntax says we want to use the NgFor directive on this attribute. You can think of NgFor akin to a for loop; the idea is that we're creating a new DOM element for every item in a collection.

The value states: "let name of names". names is our array of names as specified on the UserListComponent object. let name is called a reference. When we say "let name of names" we're saying loop over each element in names and assign each one to a local variable called name.

The NgFor directive will render one li tag for each entry found on the names array and declare a local variable name to hold the current item being iterated. This new variable will then be replaced inside the Hello {{ name }} snippet.

We didn't have to call the reference variable name. We could just as well have written:

```
<li *ngFor="let foobar of names">Hello {{ foobar }}</li>
```

But what about the reverse? Quiz question: what would have happened if we wrote:

```
<li *ngFor="let name of foobar">Hello {{ name }}</li>
```

Answer: We'd get an error because foobar isn't a property on the component.

NgFor repeats the element that the ngFor is called. That is, we put it on the li tag and not the ul tag because we want to repeat the list element (li) and not the list itself (ul).

Note that the capitalization here isn't a typo: NgFor is the capitalization of the class that implements the logic and ngFor is the "selector" for the attribute we want to use.

If you're feeling adventurous you can learn a lot about how the Angular core team writes Components by reading the source directly. For instance, you can find the source of the NgFor directive here[^18].

[^18]: https://github.com/angular/angular/blob/master/packages/common/src/directives/ng_for_of.ts

When we reload the page now, we'll see that we now have one li for each string in the array:

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_55_0.png)

Application with Data

### Using the User Item Component

Remember that earlier we created a UserItemComponent? Instead of rendering each name within the UserListComponent, we ought to use UserItemComponent as a child component - that is, instead of rendering the text Hello and the name directly, we should let our UserItemComponent specify the template (and functionality) of each item in the list.

To do this, we need to do three things:

- 1. Configure the UserListComponent to render to UserItemComponent (in the template)
- 2. Configure the UserItemComponent to accept the name variable as an input and
- 3. Configure the UserListComponent template to pass the name to the UserItemComponent.

Let's perform these steps one-by-one.

### Rendering the UserItemComponent

Our UserItemComponent specifies the selector app-user-item - let's add that tag to our template:

code/first-app/angular-hello-world/src/app/user-list/user-list.component.html

```
<ul>
    <li *ngFor="let name of names">
      <app-user-item></app-user-item>
    </li>
  </ul>
```

Notice that we swapped out the text Hello and the name for the tag app-user-item.

If we reload our browser, this is what we will see:

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_57_0.png)

## Application with Data

It repeats, but something is wrong here - every name says “Felipe”! We need a way to pass data into the child component.

Thankfully, Angular provides a way to do this: the @Input decorator.

## Accepting Inputs

Remember that in our UserItemComponent we had set this.name = 'Felipe'; in the constructor of that component. Now we need to change this component to accept a value for this property.

Here's what we need to change on our UserItemComponent:

code/first-app/angular-hello-world/src/app/user-item/user-item.component.ts

```
import {
  Component,
  OnInit,
  Input } from '@angular/core';

@Component({
  selector: 'app-user-item',
  templateUrl: './user-item.component.html',
  styleUrls: ['./user-item.component.css']
})
export class UserItemComponent implements OnInit {
  @Input() name: string; // <-- added Input annotation

  constructor() {
    // removed setting name
  }

  ngOnInit() {
  }
}
```

Notice that we changed the name property to have a decorator of @Input. We talk a lot more about Inputs (and Outputs) in the next chapter, but for now, know that this syntax allows us to pass in a value from the parent template.

In order to use Input we also had to add it to the list of constants in import.

Lastly, we don't want to set a default value for name so we remove that from the constructor.

So now that we have a name Input, how do we actually use it?

## Passing an Input value

To pass values to a component we use the bracket [] syntax in our template - let's take a look at our updated template:

code/first-app/angular-hello-world/src/app/user-list/user-list.component.html

```
<ul>
  <li *ngFor="let name of names">
    <app-user-item [name]="name"></app-user-item>
  </li>
</ul>
```

Notice that we've added a new attribute on our app-user-item tag: [name]="name". In Angular when we add an attribute in brackets like [foo] we're saying we want to pass a value to the input named foo on that component.

In this case notice that the name on the right-hand side comes from the let name ... statement in ngFor. That is, consider if we had this instead:

```
<li *ngFor="let individualUserName of names">
  <app-user-item [name]="individualUserName"></app-user-item>
</li>
```

The [name] part designates the Input on the UserItemComponent. Notice that we're not passing the literal string "individualUserName" instead we're passing the value of individualUserName, which is, on each pass, the value of an element of names.

We talk more about inputs and outputs in detail in the next chapter. For now, know that we've:

- 1. Iterating over names
- 2. Creating a new UserItemComponent for each element in names and
- 3. Passing the value of that name into the name Input property on the UserItemComponent

Now our list of names works!
