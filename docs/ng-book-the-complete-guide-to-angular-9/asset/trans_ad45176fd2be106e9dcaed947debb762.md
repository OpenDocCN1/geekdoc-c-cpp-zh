

### code/advanced-components/src/app/lifecycle/differs/comments-list.component.ts

```
removeComment(comment) {
    const pos = this.comments.indexOf(comment);
    this.comments.splice(pos, 1);
}
```

And finally we declare our change detection method ngDoCheck():

### code/advanced-components/src/app/lifecycle/differs/comments-list.component.ts

```
ngDoCheck(): void {
    const changes = this.differ.diff(this.comments);
    if (changes) {
        changes.forEachAddedItem(r => console.log('Added', r.item));
        changes.forEachRemovedItem(r => console.log('Removed', r.item));
    }
}
```

The iterable differ behaves the same way as the key-value differ but it only provides methods for items that were added or removed.

When we run the app now, we get the list of comments with one comment:

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_554_0.png)

### Initial state

We can also see that a few things were logged to the console, like:

- added author with Matt
- ...
- added likes with 14

Let’s see what happens when we add a new comment to the list by clicking the Add button:

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_555_0.png)

### Comment added

We can see that the iterable differs identified that we added a new object to the list (author: "Helen", comment: "Thanks!", likes: 17).

We also got individual changes to the comment object logged, as detected by the key-value differ:

```
1 added author with Helen
2 added comment with Thanks!
3 added likes with 17
```

Now we can click the like button for this new comment:

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_556_0.png)

### Number of likes changed

And now only the like change was detected.

If we click the Clear icon, it will remove the comment key from the comment object:

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_557_0.png)

### Comment text cleared

And the log confirms that we removed that key.

Finally, let's remove the last comment, by clicking the Remove icon:

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_558_0.png)

### Comment removed

And as expected, we get a removed object log.

## AfterContentInit, AfterViewInit, AfterContentChecked and AfterViewChecked

The AfterContentInit hook is called after OnInit, right after the initialization of the content of the component or directive has finished.

The AfterContentChecked works similarly, but it’s called after the directive check has finished. The check, in this context, is the change detection system check.

The other two hooks: AfterViewInit and AfterViewChecked are triggered right after the content ones above, right after the view has been fully initialized. Those two hooks are only applicable to components, and not to directives.

Also, the AfterXXXInit hooks are only called once during the directive lifecycle, while the AfterXXXChecked hooks are called after every change detection cycle.

To better understand this, let's write another component that logs to the console during each life cycle hook. It will also have a counter that we can increment by clicking a button:

### code/advanced-components/src/app/lifecycle/all-hooks/all-hooks.component.ts

```
import {
  Component,
  OnInit,
  OnDestroy,
  DoCheck,
  OnChanges,
  AfterContentInit,
  AfterContentChecked,
  AfterViewInit,
  AfterViewChecked
} from '@angular/core';

@Component({
  selector: 'app-all-hooks',
  templateUrl: './all-hooks.component.html'
})

export class AllHooksComponent implements OnInit,
  OnDestroy, DoCheck,
  OnChanges, AfterContentInit,
  AfterContentChecked, AfterViewInit,
  AfterViewChecked {
  counter: number;

  constructor() {
    console.log('AllHooksComponent ------- [constructor]');
    this.counter = 1;
  }

  ngOnInit() {
    console.log('AllHooksComponent - OnInit');
  }

  ngOnDestroy() {
    console.log('AllHooksComponent - OnDestroy');
  }

  ngDoCheck() {
    console.log('AllHooksComponent - DoCheck');
  }
}
ngOnChanges() {
console.log('AllHooksComponent - OnChanges');
}
ngAfterContentInit() {
console.log('AllHooksComponent - AfterContentInit');
}
ngAfterContentChecked() {
console.log('AllHooksComponent - AfterContentChecked');
}
ngAfterViewInit() {
console.log('AllHooksComponent - AfterViewInit');
}
ngAfterViewChecked() {
console.log('AllHooksComponent - AfterViewChecked');
}
}
```

Now let's add it to the app component, along with a Toggle button, like the one we used for the OnDestroy hook:

### code/advanced-components/src/app/lifecycle/all-hooks/all-hooks-demo.component.html

```
<h4 class="ui horizontal divider header">
AfterContentInit, AfterViewInit, AfterContentChecked and AfterViewChecked
</h4>
<app-all-hooks
*ngIf="displayAfters"
> </app-all-hooks>
<button class="ui primary button" (click)="toggleAfters()">
Toggle
</button>
```

The final implementation for the app demo component now will look like this:

### code/advanced-components/src/app/lifecycle/all-hooks/all-hooks-demo.component.ts

```
1 import { Component, OnInit } from '@angular/core';
2
3 @Component({
4 selector: 'app-all-hooks-demo',
5 templateUrl: './all-hooks-demo.component.html',
6 styles: []
7 })
8
9 export class AllHooksDemoComponent implements OnInit {
10 displayAfters = true;
11
12 constructor() { }
13
14 ngOnInit() { }
15
16 toggleAfters(): void {
17 this.displayAfters = !this.displayAfters;
18 }
19 }
```

When the application starts, we can see each hook is logged:

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_562_0.png)

### App started

Now let's clear the console and click the Increment button:

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_563_0.png)

### After counter increment

You can see that now only the DoCheck, AfterContentChecked and AfterViewChecked hooks were triggered.

Sure enough, if we click the Toggle button:

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_564_0.png)

### App started

And click it again:

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_565_0.png)

### App started

All the hooks are triggered.

## Advanced Templates

Template elements are special elements used to create views that can be dynamically manipulated.

In order to make working with templates simpler, Angular provides some syntactic sugar to create templates, so we often don't create them by hand.

For instance, when we write:

```
1 <app-comment
2  *ngFor="let comment of comments"
3  [comment]="comment"
4  (onRemove)="removeComment($event)">
5 </app-comment>
```

This gets converted into:

```
1 <app-comment
2  template="ngFor let comment of comments; #isIndex"
3  [comment]="comment"
4  (onRemove)="removeComment($event)">
5 </app-comment>
```

Which then gets converted into:

```
1 <template
2  ngFor
3  [ngForOf]="comments"
4  let-comment="$implicit"
5  let-index="i"
6  <app-comment
7  [comment]="comment"
8  (onRemove)="removeComment($event)">
9  </app-comment>
10 </template>
```

It's important that we understand this underlying concept so we can build our own directives.

## Rewriting ngIf - ngBookIf

Let's create a directive that does exactly what ngIf does. Let's call it ngBookIf.

### ngBookIf @Directive

We start by declaring the @Directive decorator for our class:

```
@Directive({
  selector: '[ngBookIf]',
})
```

We're using [ngBookIf] as the selector because, as we learned above, when we use *ngBookIf="condition", it will be converted to:

```
<template ngBookIf [ngBookIf]="condition">
```

Since ngBookIf is also an attribute we need to indicate that we're expecting to receive it as an input.

The job of this directive should be to add the directive template contents when the condition is true and remove it when it's false.

So when the condition is true, we will use a view container. The view container is used to attach one or more views to the directive.

We will use the view container to either:

- create a new view with our directive template embedded or
- clear the view container contents.

Before we do that, we need to inject the ViewContainerRef and the TemplateRef. They will be injected with the directive's view container and template.

Here's the code we'll need:

### code/advanced-components/src/app/templates/ng-book-if/ng-book-if.directive.ts

```
export class NgBookIfDirective {
  constructor(private viewContainer: ViewContainerRef,
    private template: TemplateRef<any>) {}
}
```

Now that we have references to both the view container and the template, we will use a TypeScript property setter construct and also specify that this is an input using the Input() decorator:

