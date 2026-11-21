```
code/advanced-components/src/app/templates/ng-book-if/ng-book-if-demo.component.html
1 <button class="ui primary button" (click)="toggle()">
2   Toggle
3 </button>
4
5 <div *ngBookIf="display">
6   The message is displayed
7 </div>
```

When we run the application, we can see that the directive works as expected: when we click the Toggle button the message This message is displayed is toggled on and off the page.

# Rewriting ngFor - NgBookFor

Now let's write a simplified version of the ngFor directive that Angular provides to handle repetition of templates for a given collection.

# NgBookFor template deconstruction

This directive will be used with the *NgBookFor="let var of collection" notation.

Like we did for the previous directive, we need to declare the selector as being [NgBookFor]. However the input parameter, in this case, won't be NgBookFor only.

If we look back at how Angular converts the *something="let var in collection" notation, we can see that the final form of the element is the equivalent of:

```
1 <template something [somethingOf]="collection" let-var="$implicit">
2   <!--- ... --->
3 </template>
```

As we can see, the attribute that's being passed isn't something but somethingOf instead. That's where our directive receives the collection we're iterating on.

In the template that is generated, we're going to have a local view variable #var, that will receive the value from the $implicit local variable. That's the name of the local variable that Angular uses when "de-sugaring" the syntax into a template.