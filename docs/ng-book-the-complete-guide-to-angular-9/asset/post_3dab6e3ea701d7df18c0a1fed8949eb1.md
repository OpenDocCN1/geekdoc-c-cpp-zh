
(the tabs). The tabset and the tabs don’t make sense separately, but putting all of the logic in one component is cumbersome. So in this example, we’re going to cover how to make separate components that work together.

Let’s start writing those components in a way that we’ll be able to use the following markup:

```
<tabset>
  <tab title="Tab 1">Tab 1</tab>
  <tab title="Tab 2">Tab 2</tab>
  ...
</tabset>
```

We’re going to use Semantic UI Tab styles to render the tabs.

33)http://semantic-ui.com/modules/tab.html#examples

## ContentTabComponent

Let’s start by writing the ContentTabComponent

code/advanced-components/src/app/tabs/content-tabs-demo/content-tab.component.ts

```
import {
  Component,
  OnInit,
  Input
} from '@angular/core';

@Component({
  selector: 'tab',
  templateUrl: './content-tab.component.html'
})

export class ContentTabComponent implements OnInit {
  @Input() title: string;
  active = false;
  name: string;

  constructor() { }

  ngOnInit() { }
}
```

and the template:

code/advanced-components/src/app/tabs/content-tabs-demo/content-tab.component.html

```
<div class="ui bottom attached tab segment"
  [class.active]="active">

  <ng-content></ng-content>

</div>
```

There are not many new concepts here. We're declaring a component that will use the ContentTabComponent selector, and it will allow a title input to be set.

Then we're rendering a `<div>` and using the content projection concept we learned in the previous section to inline the contents of the `<tab>` directive inside the div.

Next we declare 3 properties on our components: `title`, `active` and `name`. One thing to notice is the `@Input('title')` decorator we added to the `title` property. This decorator is a way to ask Angular to automatically bind the value of the `input title` into the `property title`.

## ContentTabsetComponent Component

Now let's move on to the ContentTabsetComponent component that will be used to wrap the tabs:

code/advanced-components/src/app/tabs/content-tabs-demo/content-tabset.component.ts

```
import {
  Component,
  AfterContentInit,
  QueryList,
  ContentChildren
} from '@angular/core';

import { ContentTabComponent } from './content-tab.component';

@Component({
  selector: '.tabset',
  templateUrl: './content-tabset.component.html'
})

export class ContentTabsetComponent implements AfterContentInit {
  @ContentChildren(ContentTabComponent) tabs: QueryList<ContentTabComponent>;
  ngAfterContentInit(): void {
    this.tabs.toArray()[0].active = true;
  }

  setActive(tab: ContentTabComponent): void {
    this.tabs.toArray().forEach((t) => t.active = false);
    tab.active = true;
  }

  constructor() { }
}
```

and the template:

```
<div class="ui top attached tabular menu">
    <a *ngFor="let tab of tabs"
        class="item"
        [class.active]="tab.active"
        (click)="setActive(tab)">
        {{ tab.title }}
    </a>
</div>
<ng-content></ng-content>
```

Let's break down the implementation so we can learn about the new concepts it introduces.

### ContentTabsetComponent @Component Decorator

The @Component section doesn't have many new ideas. We're using the <tabs> tab as our selector.

The template itself uses ngFor to iterate through the tabs and if the tab has the active flag set to true, it will add the active CSS class to the <a> element that renders the tab.

We also specify that we are rendering the tabs themselves after the initial div, right where ng-content is.

### ContentTabsetComponent class

Now let's turn our attention to the ContentTabsetComponent class. The first new idea we see here is that the ContentTabsetComponent class is implementing AfterContentInit. This lifecycle hook will tell Angular to call a method of our class (ngAfterContentInit) once the contents of the child directives have been initialized.

### ContentTabsetComponent ContentChildren and QueryList

Next thing we do is declare the tabs property that will hold every ContentTabsetComponent component we declare inside the ContentTabsetComponent. Notice that instead of declaring this list as an array of ContentTabsetComponents, we use the class QueryList, passing a generic ContentTabsetComponent. Why is this?

QueryList is a class provided by Angular and when we use QueryList with a ContentChildren Angular populates this with the components that match the query and then keeps the items up to date if the state of the application changes.

However, QueryList requires a ContentChildren to populate it, so let's take a look at that now.

On the tabs instance variable, we add the @ContentChildren(Tab) decorator. This decorator will tell Angular to inject all the direct child directives (of the ContentTabsetComponent type) into the tabs parameter. We then assign it to the tabs property of our component. With this we now have access to all the child ContentTabsetComponent components.

### Initializing the ContentTabsetComponent

When this component is initialized, we want to make the first tab active. To do this we use the ngAfterContentInit function (that is described by the AfterContentInit hook). Notice that we use this.tabs.toArray() to cast Angular's QueryList into a native TypeScript array.

### ContentTabsetComponent setActive

Finally we define a setActive method. This method is used when we click a tab on our template e.g. using (click)="setActive(tab)". This function will iterate through all the tabs, setting their active properties to false. Then we set the tab we clicked to active.

## Using the ContentTabsetComponent

Now the next step is to code the application component that makes use of both of the components we created. Here's how we write the component:

code/advanced-components/src/app/tabs/content-tabs-demo/content-tabs-demo.component.ts

```
import { Component, OnInit } from '@angular/core';

@Component({
  selector: 'app-content-tabs-demo',
  templateUrl: './content-tabs-demo.component.html'
})
export class ContentTabsDemoComponent implements OnInit {
  tabs: any;

  constructor() { }

  ngOnInit() {
    this.tabs = [
      { title: 'About', content: 'This is the About tab' },
      { title: 'Blog', content: 'This is our blog' },
      { title: 'Contact us', content: 'Contact us here' },
    ];
  }
}
```

and template:

code/advanced-components/src/app/tabs/content-tabs-demo/content-tabs-demo.component.html

```
<tabset>
  <tab title="First tab">
    Lorem ipsum dolor sit amet, consectetuer adipiscing elit.
    Quibusdam magni quia ut harum facilis, ullam deleniti porro
    diginissimos quasi at molestiae sapiente ratus, neque voluptatum
    ad consequuntur cupiditate nemo sunt.
  </tab>

  <tab
    *ngFor="let tab of tabs"
    [title]="tab.title">
    {{ tab.content }}
  </tab>
13 <tab>
14 </tabset>
```

We're declaring that we're using tabs-sample-app as our component's selector and using the ContentTabsetComponent and ContentTabComponent components.

On the template we then create a ContentTabsetComponent and we add first a static tab (First tab) and we add a few more tabs from the tabs property of the component controller class, to illustrate how we can render tabs dynamically.

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_532_0.png)

Tabset application

## Lifecycle Hooks

Lifecycle hooks are the way Angular allows you to add code that runs before or after each step of the directive or component lifecycle.

The list of hooks Angular offers are:

- OnInit
- OnDestroy
- DoCheck
- OnChanges
- AfterContentInit
- AfterContentChecked
- AfterViewInit
- AfterViewChecked

Using these hooks each follow a similar pattern:

In order to be notified about those events you

1. declare that your directive or component class implements the interface and then
2. declare the ng method of the hook (e.g. ngOnInit)

Every method name is ng plus the name of the hook. For example, for OnInit we declare the method ngOnInit, for AfterContentInit we declare ngAfterContentInit and so on.

When Angular knows that a component implements these functions, it will invoke them at the appropriate time.

Let's take a look at each hook individually and when we would use each of them.

It is actually not mandatory for the class to implement the interface, one could just create the method of the hook. But it is considered good practice and has benefits from strong typing and editor tooling.

32https://angular.io/docs/ts/latest/guide/lifecycle-hooks.html

## OnInit and OnDestroy

The OnInit hook is called when your directive properties have been initialized, and before any of the child directive properties are initialized.
