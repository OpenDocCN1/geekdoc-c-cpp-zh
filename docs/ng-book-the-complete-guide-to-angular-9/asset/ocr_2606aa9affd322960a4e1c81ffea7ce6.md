```
import { Product } from "./product.model";
export class AppComponent {
    product: Product;
    constructor() {
        let newProduct = new Product(
            "NICEHAT",
            "A Nice Black Hat",
            "resources/images/products/black-hat.jpg",
            ["Men", "Accessories", "Hats"],
            29.99
        );
        this.product = newProduct;
    }
}
```

or more concisely:

```
export class AppComponent {
    product: Product;
    constructor() {
        this.product = new Product(
            "NICEHAT",
            "A Nice Black Hat",
            "resources/images/products/black-hat.jpg",
            ["Men", "Accessories", "Hats"],
            29.99
        );
    }
}
```

Notice that we did three things here:

+   1. We added a **constructor** - When Angular creates a new instance of this Component, it calls the constructor function. This is where we can put setup for this Component.
+   2. We described an **instance variable** - On AppComponent, when we write: `product: Product`, we're specifying that the AppComponent instances have a property product which is a Product object.
+   3. We assigned a **Product to product** - In the constructor we create an instance of Product and assigned it to the instance variable