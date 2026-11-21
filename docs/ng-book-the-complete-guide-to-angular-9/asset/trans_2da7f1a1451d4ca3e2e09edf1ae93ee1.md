
敏锐的读者可能注意到，我刚才在上面说 NgForm 会自动附加到 <form> 标签上（因为默认的 NgForm 选择器），这意味着我们不必添加 ngForm 属性就能使用 NgForm。但在这里，我们将 ngForm 放在一个属性（值）标签中。这是笔误吗？

不，这不是笔误。如果 ngForm 是属性的键，那么我们就是在告诉 Angular 我们想在这个属性上使用 NgForm。在这里，我们在赋值引用时使用 ngForm 作为属性。也就是说，我们表示求值表达式 ngForm 的值应分配给本地模板变量 f。

ngForm 已经在这个元素上了，你可以把它看作是我们“导出”了这个 FormGroup，以便在视图的其他地方引用它。

我们通过语法 (ngSubmit)="onSubmit(f.value)" 绑定到表单的 ngSubmit 动作。

- (ngSubmit) - 来自 NgForm
- onSubmit() - 将在我们的组件定义类中实现（如下）
- f.value - f 是我们上面指定的 FormGroup。而 .value 将返回此 FormGroup 的键/值对

把这一切结合起来，那一行的意思是：“当我提交表单时，在我的组件实例上调用 onSubmit，并将表单的值作为参数传递”。

## input 与 NgModel

在讨论 NgModel 之前，我们先来看看 input 标签中有几个需要注意的地方：

```
<form #f="ngForm"
    (ngSubmit)="onSubmit(f.value)"
    class="ui form">

<div class="field">
    <label for="skuInput">SKU</label>
    <input type="text"
        id="skuInput"
        placeholder="SKU"
        name="sku" ngModel>
</div>
```

- class="ui form" 和 class="field" - 这些类完全是可选的。它们来自 CSS 框架 Semantic UI*。我在一些示例中添加了它们，只是为了给它们加上漂亮的 CSS 外衣，但它们不属于 Angular。
- 标签的 "for" 属性和 input 的 "id" 属性应匹配，符合 W3C 标准**
- 我们将 placeholder 设置为 "SKU"，这只是在输入框为空时向用户提示的内容

ngModel 指令指定了一个名为 ngModel 的选择器。这意味着我们可以通过添加类似 ngModel="whatever" 的属性将其附加到 input 标签上。在这里，我们指定 ngModel 且不带属性值。

在模板中指定 ngModel 有几种不同的方法，这是第一种。当我们使用不带属性值的 ngModel 时，我们指定：

- 单向数据绑定
- 我们希望在这个表单上创建一个名为 sku 的 FormControl（因为 input 标签上的 name 属性）

NgModel 会创建一个新的 FormControl，它会自动添加到父级 FormGroup 中（在这里，即添加到表单上），然后将 DOM 元素绑定到这个新的 FormControl。也就是说，它在视图中的 `input` 标签和 `FormControl` 之间建立关联，关联是通过名称匹配的，在这里是 "sku"。

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_192_0.png)

NgModel 与 ngModel：有什么区别？一般来说，当我们使用 PascalCase，如 NgModel 时，我们指定的是类，并引用代码中定义的对象。小写（CamelCase，如 ngModel）来自指令的选择器，仅用于 DOM / 模板中。

还值得指出的是，NgModel 和 FormControl 是分离的对象。NgModel 是你在视图中使用的指令，而 FormControl 是用于表示表单中数据和验证的对象。

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_192_1.png)

有时我们希望使用 ngModel 进行双向绑定，就像在 Angular 1 中所做的那样。我们将在本章末尾探讨如何实现这一点。

## Simple SKU Form：组件定义类

现在让我们看看我们的类定义：

```
export class DemoFormSkuComponent implements OnInit {

  constructor() { }

  ngOnInit() {
  }

  onSubmit(form: any): void {
    console.log('you submitted value:', form);
  }
}
```

这里我们的类定义了一个函数：onSubmit。这是表单提交时调用的函数。目前，我们只会将传入的值通过 console.log 输出。

### 试一下！

把所有内容结合起来，我们的代码清单如下：

```
import { Component, OnInit } from '@angular/core';

@Component({
  selector: 'app-demo-form-sku',
  templateUrl: './demo-form-sku.component.html',
  styles: []
})
export class DemoFormSkuComponent implements OnInit {
  constructor() { }

  ngOnInit() {
  }

  onSubmit(form: any): void {
    console.log('you submitted value:', form);
  }
}
```

以及模板：

```
<div class="ui raised segment">
  <h2 class="ui header">Demo Form: Sku</h2>
  <form #f="ngForm"
    (ngSubmit)="onSubmit(f.value)"
    class="ui form">
    <div class="field">
      <label for="skuInput">SKU</label>
      <input type="text"
        id="skuInput"
        placeholder="SKU"
        name="sku" ngModel>
    </div>
    <button type="submit" class="ui button">Submit</button>
  </form>
</div>
```

如果我们在浏览器中试一下，它看起来是这样的：

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_194_0.png)

Demo 表单：SKU - 简单版本，已提交

## 使用 FormBuilder

使用 ngForm 隐式构建我们的 FormControls 和 FormGroups 很方便，但定制选项不多。配置表单更灵活、更常见的方法是使用 FormBuilder。

FormBuilder 是一个名副其实的辅助类，可帮助我们构建表单。如你所记得，表单由 FormControls 和 FormGroups 组成，而 FormBuilder 帮助我们创建它们（你可以把它看作一个“工厂”对象）。

让我们将 FormBuilder 添加到之前的示例中。让我们看看：

- 如何在组件定义类中使用 FormBuilder
- 如何在视图中的表单上使用我们的自定义 FormGroup

### 使用 FormBuilder 的响应式表单

对于这个组件，我们将使用 formGroup 和 formControl 指令，这意味着我们需要导入相应的类。我们首先这样导入它们：

```
import { Component, OnInit } from '@angular/core';
import {
  FormBuilder,
  FormGroup
} from '@angular/forms';
```

### 使用 FormBuilder

我们通过在组件类的构造函数中创建一个参数来注入 FormBuilder：

> “注入”是什么意思？我们之前没有详细讨论过依赖注入（DI）或 DI 与层级树的关系，所以上一句可能不太容易理解。我们会在依赖注入章节中详细讨论依赖注入，如果你想深入了解，可以去那里查看。

从高层次来看，依赖注入是一种告诉 Angular 此组件正常运行所需依赖项的方式。

```
import { Component, OnInit } from '@angular/core';
import {
  FormBuilder,
  FormGroup
} from '@angular/forms';

@Component({
  selector: 'app-demo-form-sku-with-builder',
  templateUrl: './demo-form-sku-with-builder.component.html',
  styles: []
})
export class DemoFormSkuWithBuilderComponent implements OnInit {
  myForm: FormGroup;

  constructor(fb: FormBuilder) {
    this.myForm = fb.group({
      'sku': ['ABC123']
    });
  }

  ngOnInit() {
  }

  onSubmit(value: string): void {
    console.log('you submitted value: ', value);
  }
}
```

在注入期间，会创建一个 FormBuilder 实例，我们将其分配给 fb 变量（在构造函数中）。

我们将在 FormBuilder 上使用两个主要函数：

- control - 创建一个新的 FormControl
- group - 创建一个新的 FormGroup

请注意，我们在这个类上设置了一个名为 myForm 的新实例变量。（我们也可以轻松地将其命名为 form，但我想区分我们的 FormGroup 和之前的表单。）
