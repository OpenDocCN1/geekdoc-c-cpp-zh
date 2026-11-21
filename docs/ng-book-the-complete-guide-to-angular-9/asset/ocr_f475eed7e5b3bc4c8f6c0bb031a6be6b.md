# # ProductRowComponent Configuration

The ProductRowComponent uses a lot of the ideas we've covered so far:

```
code/how-angular-works/inventory-app/src/app/product-row/product-row.component.ts
1 import {
2   Component,
3   Input,
4   HostBinding
5 } from '@angular/core';
6 import { Product } from './product.model';
7
8 /**
9  * @ProductRow: A component for the view of single Product
10  */
11 @Component({
12   selector: 'product-row',
13   templateUrl: './product-row.component.html',
14 })
15 export class ProductRowComponent {
16   @Input() product: Product;
17   @HostBinding('attr.class') cssClass = 'item';
18 }
```

We start by defining the selector of product-row. We've seen this several times now - this defines that this component will match the tag product-row.

Next we define that this row takes an @Input of product. This instance variable will be set to the Product that was passed in from our parent Component.

The hostBinding decoration is new - it lets us set attributes on the host element. The host is the element this component is attached to.

In this case, we're using the Semantic UI item class60. Here when we say@HostBinding('attr.class') cssClass = 'item'; we're saying that we want to attach the CSS class item to the host element.

60http://semantic-ui.com/views/item.html