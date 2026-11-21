

```
39   }
40
41   productWasSelected(product: Product): void {
42     console.log('Product clicked: ', product);
43   }
44 }
```

而模板为：

```
code/how-angular-works/inventory-app/src/app/app.component.html

1   <div class="inventory-app">
2     <products-list
3       [productList]="products"
4       (onProductSelected)="productWasSelected($event)">
5     </products-list>
6   </div>
```

## ProductsListComponent 组件

既然我们已经有了顶级应用组件，现在来编写 ProductsListComponent，它将渲染产品行列表。

我们希望允许用户选择 **一个** Product，并跟踪当前选中的是哪个 Product。ProductsListComponent 是做这件事的绝佳位置，因为它同时“了解”所有 Product。

让我们分三步编写 ProductsListComponent：

- 配置 ProductsListComponent 的 @Component 选项
- 编写 ProductsListComponent 控制器类
- 编写 ProductsListComponent 视图模板

### 配置 ProductsListComponent 的 @Component 选项

让我们来看看 ProductsListComponent 的 @Component 配置：

```
code/how-angular-works/inventory-app/src/app/products-list/products-list.component.ts
1 import {
2   Component,
3   EventEmitter,
4   Input,
5   Output,
6 } from '@angular/core';
7 import { Product } from './product.model';
8
9 /**
10  * #ProductsList: A component for rendering all ProductRows and
11  * storing the currently selected Product
12  */
13 @Component({
14   selector: 'products-list',
15   templateUrl: './products-list.component.html'
16 })
17 export class ProductsListComponent {
18   /**
19   * @input productList - the Product[] passed to us
20  */
21  @Input() productList: Product[];
22
23  /**
24   * @output onProductSelected - outputs the current
25   * Product whenever a new Product is selected
26  */
27  @Output() onProductSelected: EventEmitter<Product>;
```

我们为 ProductsListComponent 从一个熟悉的选项开始：selector。这个 selector 意味着我们可以使用标签 <products-list> 来放置我们的 ProductsListComponent。我们还定义了两个属性 productList 和 onProductSelected。请注意，productList 带有 @Input() 注解，表示它是一个输入，而 onProductSelected 带有 @Output() 注解，表示它是一个输出。

### 组件输入

输入指定了我们希望组件接收的参数。要指定一个输入，我们在组件类属性上使用 @Input() 装饰器。

当我们指定一个 Component 接收输入时，预期定义类中会有一个实例变量来接收该值。例如，假设我们有以下代码：

```
import { Component, Input } from "@angular/core";

@Component({
  selector: "my-component"
})
class MyComponent {
  @Input() name: string;
  @Input() age: number;
}
```

name 和 age 输入映射到 MyComponent 类实例上的 name 和 age 属性。

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_142_0.png)

如果我们需要为属性和特性使用两个不同的名称，例如可以写 @Input('firstname') name: String，但 Angular 风格指南建议避免这样做。

如果我们想在另一个模板中使用 MyComponent，我们可以这样写：`<my-component [name]="myName" [age]="myAge"></my-component>`。

请注意，特性名称与输入名称匹配，而输入名称又与 MyComponent 属性名称匹配。然而，这些不一定总是匹配。

例如，假设我们希望特性键和实例属性不同。也就是说，我们希望这样使用我们的组件：

```
<my-component [shortName]="myName" [oldAge]="myAge"></my-component>
```

要做到这一点，我们需要更改 inputs 选项中字符串的格式：

```
@Component({
  selector: "my-component",
})
class MyComponent {
  @Input("shortName") name: string;
  @Input("oldAge") age: number;
}
```

- 属性名称（name, age）表示该传入属性在控制器中将如何可见（“绑定”）。
- @Input 参数（shortName, oldAge）配置属性对“外部世界”的可见性。

### 通过输入传递产品

如果你记得，在我们的 AppComponent 中，我们通过 [productList] 输入将产品传递给了 products-list：

```
code/how-angular-works/inventory-app/src/app/app.component.html

1  <div class="inventory-app">
2    <products-list
3      [products]="products"
4      (onProductSelected)="productWasSelected($event)">
5    </products-list>
6  </div>
```

希望现在这种语法更有意义了：我们正在通过 ProductsListComponent 上的一个输入传递 this.products（在 AppComponent 上）的值。

### 组件输出

当你想要从组件向外部世界发送数据时，你使用输出绑定。

假设我们正在编写的组件有一个按钮，并且我们需要在该按钮被点击时执行某些操作。

做到这一点的方法是将按钮的 `click` 输出绑定到我们组件控制器上声明的方法。你使用 `(output)="action"` 语法来做到这一点。

这里有一个示例，我们保持一个计数器，并根据按下哪个按钮来递增（或递减）：

```
@Component({ selector: 'counter', template: {{ value }} <button (click)="increase()">Increase</button> <button (click)="decrease()">Decrease</button> }) class Counter { value: number;
constructor() {
  this.value = 1;
}
increase() {
  this.value = this.value + 1;
  return false;
}
decrease() {
  this.value = this.value - 1;
  return false;
}
}
```

在这个示例中，我们说每次点击第一个按钮时，我们希望调用控制器上的 `increase()` 方法。同样，当点击第二个按钮时，我们希望调用 `decrease()` 方法。

括号属性语法如下所示：`(output)="action"`。在这种情况下，我们正在监听的输出是这个按钮上的 `click` 事件。还有许多其他内置事件我们可以监听，例如：mousedown、mousemove、dbl-click 等等。

在这个示例中，该事件是组件 *内部* 的。也就是说，调用 `increase()` 会递增 `this.value`，但没有效果会离开这个组件。在创建我们自己的组件时，我们也可以暴露“公共事件”（组件输出），这些事件允许组件与外部世界通信。

这里需要理解的关键是，在视图中，我们可以使用 `(output)="action"` 语法来监听事件。

## 发出自定义事件

假设我们想要创建一个发出自定义事件的组件，就像上面的 click 或 mousedown 一样。要创建自定义输出事件，我们需要做三件事：

1. 在 @Component 配置中指定输出
2. 将 EventEmitter 附加到输出属性
3. 在 EventEmitter 上在适当的时间发出事件

> 也许 EventEmitter 对你来说很陌生。别慌！这并不难。EventEmitter 是一个帮助你实现观察者模式的对象。也就是说，它是一个将：
> 
> 1. 维护订阅者列表，以及
> 2. 向它们发布事件
> 
> 的对象。

就是这样。

这里有一个简短而精彩的示例，展示了如何使用 EventEmitter

```
let ee = new EventEmitter(); ee.subscribe((name: string) => console.log("hello ${name}")); ee.emit("Nate");
// -> "Hello Nate"
```

当我们将 EventEmitter 分配给输出时，Angular 会自动为我们订阅。你不需要自己进行订阅（尽管在特殊情况下，如果你愿意，可以添加自己的订阅）。

这里有一个示例，展示了我们如何编写具有输出的组件：

```
@Component({
  selector: "single-component",
  template: `
    <button (click)="liked()">like it?</button>
  `
})
class SingleComponent {
  @Output() putRingOnIt: EventEmitter<string>;

  constructor() {
    this.putRingOnIt = new EventEmitter();
  }

  liked(): void {
    this.putRingOnIt.emit("oh oh oh");
  }
}
```

请注意，我们完成了所有三个步骤：1. 指定了输出，2. 创建了一个我们附加到输出属性 putRingOnIt 的 EventEmitter，3. 在 liked 被调用时发出了一个事件。

如果我们想在父组件中使用这个输出，我们可以这样做：

```
@Component({
  selector: "club",
  template: `
    <div>
      <single-component
        (putRingOnIt)="ringWasPlaced($event)"
        ></single-component>
    </div>
  `
})
class ClubComponent {
  ringWasPlaced(message: string) {
    console.log('Put your hands up: ${message}');
  }
}
```

// logged -> "Put your hands up: oh oh oh"

再次，请注意：

