

```
code/forms/src/app/demo-form-ng-model/demo-form-ng-model.component.ts

export class DemoFormNgModelComponent {
  productName: string;

  constructor() {
    this.productName = "ng-book: The Complete Guide to Angular"
  }

  onSubmit(value: string): void {
    console.log('You submitted value : ', value);
  }
}
```

请注意，我们只是将 `productName : string` 存储为实例变量。

接下来，让我们在 input 标签上使用 ngModel：

```
code/forms/src/app/demo-form-ng-model/demo-form-ng-model.component.html

<label for="productNameInput">Product Name</label>
<input type="text"
  id="productNameInput"
  placeholder="Product Name"
  name="productName"
  [(ngModel)]="productName">
```

现在请注意一点 - ngModel 的语法很有趣：我们在 ngModel 属性周围同时使用了方括号和圆括号！其意图是表明我们同时使用了输入 [] 方括号和输出 () 圆括号。这是双向绑定的一个标志。

最后，让我们在视图中显示 productName 值：

```
code/forms/src/app/demo-form-ng-model/demo-form-ng-model.component.html

<div class="ui info message">
  The product name is: {{productName}}
</div>
```

效果如下：

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_212_0.png)

带 ngModel 的演示表单

简单！

## 总结

表单有很多活动部件，但 Angular 使其变得相当简单。一旦你掌握了如何使用 FormGroups、FormControls 和 Validations，之后就很容易了！

## 依赖注入

随着程序规模的增长，应用的各部分需要与其他模块通信。当模块 A 需要模块 B 才能运行时，我们说 B 是 A 的 *依赖*。

获取依赖最常见的方法之一就是简单地 *导入* 文件。例如，在这个假设的模块中，我们可能会这样做：

```
// in A.ts
import { B } from "B"; // a dependency!

B.foo(); // using B
```

在许多情况下，简单地 *导入* 代码就足够了，但有时我们需要以更复杂的方式提供依赖。例如，我们可能希望：

- * 在测试期间将 B 的实现替换为 MockB
- * 在整个应用中共享 B 类的 *单个实例*（例如，*单例* 模式）
- * 每次使用 B 类时都创建一个 *新实例*（例如，*工厂* 模式）

依赖注入可以解决这些问题。

依赖注入（DI）是一种系统，用于使程序的各部分能够被程序的其他部分访问，并且我们可以配置这种访问方式。

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_213_0.png)

思考“注入器”的一种方式是将其视为 *new* 运算符的替代品。也就是说，不使用语言提供的 *new* 运算符，依赖注入让我们配置对象 *如何* 创建。

依赖注入一词既用于描述一种设计模式（在许多不同的框架中使用），也用于描述内置于 Angular 中的 DI 的 *特定实现*。

使用依赖注入的主要好处是，客户端组件不需要知道 **_如何创建依赖_**。客户端组件只需要知道如何 **_交互_** 这些依赖。这都非常抽象，所以让我们深入代码。

## 如何使用本章

本章是 Angular DI 系统和概念的导览。你可以在 code/dependency-injection 中找到本章的代码。

阅读本章时，请切换到项目目录并运行以下命令来运行演示项目：

```
npm install npm start
```

作为预览，要使依赖注入工作，需要在 NgModules 中进行配置。起初，要弄清楚“事物从哪里来”可能会有点令人困惑。

示例代码包含完整的、可运行的示例及其所有上下文。因此，如果你感到迷失，我们鼓励你在阅读本章的同时查看示例代码。

## 注入示例：PriceService

让我们想象一下，我们正在构建一个商店，其中有产品，我们需要计算该产品在销售税后的最终价格。为了计算该产品的完整价格，我们使用一个 PriceService，它将以下内容作为输入：

- * 产品的基础价格和
- * 我们要销售到的州。

然后返回该产品的最终价格，加上税：

```
export class PriceService {
constructor() { }

calculateTotalPrice(basePrice: number, state: string) {
// e.g. Ignore that in our "real" application we're
// accessing a real database of state sales tax amounts
const tax = Math.random();

return basePrice + tax;
}
}

```

在这个服务中，calculateTotalPrice 函数将获取产品的 basePrice 和州，并返回产品的总价格。

假设我们想在 Product 模型上使用此服务。没有依赖注入时，它可能如下所示：

```
import { PriceService } from './price.service';

export class Product {
service: PriceService;
basePrice: number;

constructor(basePrice: number) {
this.service = new PriceService(); // <-- create directly ("hardcoded")
this.basePrice = basePrice;
}

totalPrice(state: string) {
return this.service.calculateTotalPrice(this.basePrice, state);
}
}

```

现在想象我们需要为这个 Product 类编写测试。我们可以这样写测试：

```
import { Product } from './product';
describe('Product', () => {
  let product;
  beforeEach(() => {
    product = new Product(11);
  });
  describe('price', () => {
    it('is calculated based on the basePrice and the state', () => {
      expect(product.totalPrice('FL')).toBe(11.66); // --- hmmm
    });
  });
});
```

这个测试的问题是，我们实际上不知道佛罗里达州（'FL'）的税率确切值是多少。即使我们通过调用 API 或调用数据库以“真实”方式实现了 PriceService，我们也面临以下问题：

- API 需要可用（或数据库需要运行）并且
- 我们需要知道编写测试时佛罗里达州的准确税率。

如果我们想在不依赖外部资源的情况下测试 Product 的 price 方法，该怎么办？在这种情况下，我们通常会模拟 PriceService。例如，如果我们知道 PriceService 的接口，我们可以编写一个 MockPriceService，它将始终给出可预测的计算（且不依赖数据库或 API）。

这是 IPriceService 的接口：

```
export interface IPriceService {
  calculateTotalPrice(basePrice: number, state: string): number;
}
```

这个接口只定义一个函数：calculateTotalPrice。现在我们可以编写一个符合此接口的 MockPriceService，我们将仅在测试中使用它：

```
code/dependency-injection/src/app/price-service-demo/price.service.mock.ts

import { IPriceService } from './price-service.interface';
export class MockPriceService implements IPriceService {
  calculateTotalPrice(basePrice: number, state: string) {
    if (state === 'FL') {
      return basePrice + 0.66; // it's always 66 cents!
    }
    return basePrice;
  }
}
```

现在，仅仅因为我们编写了 MockPriceService 并不意味着我们的 Product 会使用它。为了使用此服务，我们需要修改 Product 类：

```
code/dependency-injection/src/app/price-service-demo/product.model.ts

import { IPriceService } from './price-service.interface';
export class Product {
  service: IPriceService;
  basePrice: number;
  constructor(service: IPriceService, basePrice: number) {
    this.service = service; // <-- passed in as an argument!
    this.basePrice = basePrice;
  }
  totalPrice(state: string) {
    return this.service.calculateTotalPrice(this.basePrice, state);
  }
}
```

现在，在创建 Product 时，使用 Product 类的客户端负责决定将哪个具体的 PriceService 实现提供给新实例。

有了这个更改，我们可以稍微调整测试，摆脱对不可预测的 PriceService 的依赖：

