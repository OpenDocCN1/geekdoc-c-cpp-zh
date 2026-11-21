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

If you're feeling adventurous you can learn a lot about how the Angular core team writes Components by reading the source directly. For instance, you can find the source of the NgFor directive here18.

When we reload the page now, we'll see that we now have one li for each string in the array:

18https://github.com/angular/angular/blob/master/packages/common/src/directives/ng_for_of.ts