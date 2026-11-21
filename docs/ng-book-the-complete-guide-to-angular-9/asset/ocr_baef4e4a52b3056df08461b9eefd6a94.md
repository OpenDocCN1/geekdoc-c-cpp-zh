# Inputs and Outputs

When we use products-list we're using a key feature of Angular components: inputs and outputs:

```
<products-list
  [productList]="products"        <-- input -->
  (onProductSelected)="productWasSelected($event)"> <-- output -->
</products-list>
```

The [squareBrackets] pass inputs and the (parentheses) handle outputs.

Data flows in to your component via input bindings and events flow out of your component through output bindings.

Think of the set of input + output bindings as defining the public API of your component.

# [squareBrackets] pass inputs

In Angular, you pass data into child components via inputs.

In our code where we show:

```
<products-list
  [productList]="products"
</products-list>
```

We're using an input of the ProductList component.

It can be tricky to understand where products/productList are coming from. There are two sides to this attribute:

+   - [productList] (the left-hand side) and
+   - "products" (the right-hand side)

The left-hand side [productList] says we want to use the productList input of the products-list component (we'll show how to define that in a moment).

The right-hand side "products" says that we want to send the value of the expression products. That is, the array this.products in the AppComponent class.