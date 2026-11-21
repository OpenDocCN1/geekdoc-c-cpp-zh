
```
code/advanced-components/src/app/templates/ng-book-for/ng-book-for-demo.component.html
<ul>
  <li *ngBookFor="let p of people">
    {{ p.name }} is {{ p.age }}
    <a href (click)="remove(p)">Remove</a>
  </li>
</ul>

<div class="ui form">
  <div class="fields">
    <div class="field">
      <label>Name</label>
      <input type="text" #name placeholder="Name">
    </div>
    <div class="field">
      <label>Age</label>
      <input type="text" #age placeholder="Age">
    </div>
  </div>

  <div class="ui submit button"
    (click)="add(name, age)">
    Add
  </div>
</div>
```

We're using our directive to iterate through a list of people:

```
code/advanced-components/src/app/templates/ng-book-for/ng-book-for-demo.component.html
<ul>
  <li *ngBookFor="let p of people">
    {{ p.name }} is {{ p.age }}
    <a href (click)="remove(p)">Remove</a>
  </li>
</ul>
```

When we click Remove we remove the item from the collection, triggering the change detection.

We also provide a form that allows adding items to the collection:

```
code/advanced-components/src/app/templates/ng-book-for/ng-book-for-demo.component.html

<div class="ui form">
  <div class="fields">
    <div class="field">
      <label>Name</label>
      <input type="text" #name placeholder="Name">
    </div>
    <div class="field">
      <label>Age</label>
      <input type="text" #age placeholder="Age">
    </div>
  </div>
  <div class="ui submit button"
    (click)="add(name, age)">
    Add
  </div>
</div>
```

## Change Detection

As a user interacts with our app, data (state) changes and our app needs to respond accordingly.

One of the big problems any modern JavaScript framework needs to solve is how to figure out when changes have happened and re-render components accordingly.

In order to make the view react to changes to components state, Angular uses change detection.

What are the things that can trigger changes in a component's state? The most obvious thing is user interaction. For instance, if we have a component:

```
@Component({
  selector: 'my-component',
  template: `
    <button (click)="changeName()">Change!</button>
  `,
})
class MyComponent {
  name: string;
  constructor() {
    this.name = 'Felipe';
  }

  changeName() {
    this.name = 'Nate';
  }
}
```

We can see that when the user clicks on the Change! button, the component's name property will change.

Another source of change could be, for instance, a HTTP request:

```
@Component({
  selector: 'my-component',
  template: `{{name}}`
})
class MyComponent {
  name: string;
  constructor(private http: HttpClient) {
    this.http.get('/names/')
      .map(res => res.json())
      .subscribe(data => this.name = data.name);
  }
}
```

And finally, we could have a timer that would trigger the change:

```
@Component({
  selector: 'my-component',
  template: `
  Name: {{name}}
  `,
})
class MyComponent {
  name: string;
  constructor() {
    setTimeout(() => this.name = 'Felipe', 2000);
  }
}
```

But how does Angular become aware of these changes?

The first thing to know is that each component gets a change detector.

Like we've seen before, a typical application will have a number of components that will interact with each other, creating a dependency tree like below:

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_578_0.png)

Component tree

For each component on our tree, a change detector is created and so we end up with a tree of change detectors:

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_579_0.png)

## Change detector tree

When one of the components change, no matter where it is in the tree, a change detection pass is triggered for the whole tree. This happens because Angular scans for changes from the top component node, all the way to the bottom leaves of the tree.

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_580_0.png)

## Default change detection

In our diagram above, the component in blue changed, but as we can see, it triggered checks for the whole component tree. Objects that were checked are indicated in red (note that the component itself was also checked).

It is natural to think that this check may be a very expensive operation. However, due to a number of optimizations (that may make Angular code eligible for further optimization by the JavaScript engine), it's actually surprisingly fast.

## Customizing Change Detection

There are times that the built-in or default change detection mechanism may be overkill. One example is if you're using immutable objects or if your application architecture relies on observables. In these cases, Angular provides mechanisms for configuring the change detection system so that you get very fast performance.

The first way to change the change detector behavior is by telling a component that it should only be checked if one of its input values change.

To recap, an input value is an attribute your component receives from the outside world. For instance, in this code:

```
class Person {
  constructor(public name: string, public age: string) {}
}

@Component({
  selector: 'mycomp',
  template: `
    <div>
      <span class="name">{{ person.name }}</span>
      is {{ person.age }} years old.
    </div>
  `
})
class MyComp {
  @Input() person: Person;
}
```

We have person as an input attribute. Now, if we want to make this component change only when its input attribute changes, we just need to change the change detection strategy, by setting its changeDetection attribute to ChangeDetectionStrategy.OnPush.

> By the way, if you're curious, the default value for changeDetection is ChangeDetectionStrategy.Default.

Let's write a small experiment with two components. The first one will use the default change detection behavior and the other will use the OnPush strategy:

```
code/advanced-components/src/app/change-detection/on-push-demo/profile.model.ts

/**
 * User Profile object, stores the first and
 * Last name as well as a function that gives the time
 * */
export class Profile {
  constructor(public first: string, public last: string) {}

  lastChanged() {
    return new Date();
  }
}
```

So we start with some imports and we declare a `Profile` class that will be used as the input in both of our components. Notice that we also created a method called `lastChange()` on the `Profile` class. It will help us determine when the change detection is triggered. When a given component is marked as needing to be checked, this method will be called, since it's present on the template. So this method will reliably indicate the last time the component was checked for changes.

Next, we declare the `DefaultChangeDetectionComponent` that will use the default change detection strategy:

```
code/advanced-components/src/app/change-detection/on-push-demo/default-change-detection.component.ts

import {
  Component,
  Input
} from '@angular/core';
import { Profile } from './profile.model';

@Component({
  selector: 'app-default-change-detection',
  templateUrl: './default-change-detection.component.html'
})
export class DefaultChangeDetectionComponent {
  @Input() profile: Profile;
}
```

and template:

```
code/advanced-components/src/app/change-detection/on-push-demo/default-change-detection.component.html

<h4 class="ui horizontal divider header">
Default Strategy
</h4>

<form class="ui form">
<div class="field">
<label>First Name</label>
<input
type="text"
[(ngModel)]="profile.first"
name="first"
placeholder="First Name">
</div>
<div class="field">
<label>Last Name</label>
<input
type="text"
[(ngModel)]="profile.last"
name="last"
placeholder="Last Name">
</div>
</form>

<h5><em>Updates if either changes (e.g. more often)</em></h5>
<div>
[{{profile.lastChanged()} | date:'medium'}]
</div>
```

And a second component using OnPush strategy:

```
code/advanced-components/src/app/change-detection/on-push-demo/on-push-change-detection.component.ts

import {
  Component,
  Input,
  ChangeDetectionStrategy
} from '@angular/core';
import { Profile } from './profile.model';

@Component({
  selector: 'app-on-push-change-detection',
  changeDetection: ChangeDetectionStrategy.OnPush,
  templateUrl: './on-push-change-detection.component.html'
})
export class OnPushChangeDetectionComponent {
  @Input() profile: Profile;
}
```

As we can see, both components use the same template. The only thing that is different is the header.

Finally, let's add the component that will render both components side by side:

```
code/advanced-components/src/app/change-detection/on-push-demo/on-push-demo.component.ts

import { Component } from '@angular/core';
import { Profile } from './profile.model';

@Component({
  selector: 'app-on-push-demo',
  template: `
  <div class="ui page grid">
    <div class="column area">
      <app-default-change-detection
       [profile]="profile1">
      </app-default-change-detection>
    </div>
    <div class="column area">
      <app-on-push-change-detection
      [profile]="profile2">
    </app-on-push-change-detection>
  </div>
</div>
```
```
