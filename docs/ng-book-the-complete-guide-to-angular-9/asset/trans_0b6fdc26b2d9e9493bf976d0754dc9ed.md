

（标签页）。标签组和标签页分开使用都没有意义，但将所有逻辑都放在一个组件中很麻烦。所以在这个示例中，我们将介绍如何创建能够协同工作的独立组件。

让我们开始编写这些组件，以便能够使用以下标记：

```
<tabset>
  <tab title="Tab 1">Tab 1</tab>
  <tab title="Tab 2">Tab 2</tab>
  ...
</tabset>
```

我们将使用 Semantic UI Tab 样式来渲染标签页。

33)http://semantic-ui.com/modules/tab.html#examples

## ContentTabComponent

让我们先编写 ContentTabComponent

code/advanced-components/src/app/tabs/content-tabs-demo/content-tab.component.ts

```
import {
  Component,
  OnInit,
  Input
} from '@angular/core';

@Component({
  selector: 'tab',
  templateUrl: './content-tab.component.html'
})

export class ContentTabComponent implements OnInit {
  @Input() title: string;
  active = false;
  name: string;

  constructor() { }

  ngOnInit() { }
}
```

和模板：

code/advanced-components/src/app/tabs/content-tabs-demo/content-tab.component.html

```
<div class="ui bottom attached tab segment"
  [class.active]="active">

  <ng-content></ng-content>

</div>
```

这里没有太多新概念。我们正在声明一个将使用 ContentTabComponent 选择器的组件，并且它将允许设置标题输入。

然后我们渲染一个 `<div>`，并使用在上一节中学习的内容投影概念，将 `<tab>` 指令的内容内联到 div 中。

接下来我们在组件上声明 3 个属性：`title`、`active` 和 `name`。需要注意的是，我们为 `title` 属性添加了 `@Input('title')` 装饰器。这个装饰器是一种要求 Angular 自动将 `input title` 的值绑定到 `property title` 的方式。

## ContentTabsetComponent Component

现在让我们继续介绍将用于包装标签页的 ContentTabsetComponent 组件：

code/advanced-components/src/app/tabs/content-tabs-demo/content-tabset.component.ts

```
import {
  Component,
  AfterContentInit,
  QueryList,
  ContentChildren
} from '@angular/core';

import { ContentTabComponent } from './content-tab.component';

@Component({
  selector: '.tabset',
  templateUrl: './content-tabset.component.html'
})

export class ContentTabsetComponent implements AfterContentInit {
  @ContentChildren(ContentTabComponent) tabs: QueryList<ContentTabComponent>;
  ngAfterContentInit(): void {
    this.tabs.toArray()[0].active = true;
  }

  setActive(tab: ContentTabComponent): void {
    this.tabs.toArray().forEach((t) => t.active = false);
    tab.active = true;
  }

  constructor() { }
}
```

和模板：

```
<div class="ui top attached tabular menu">
    <a *ngFor="let tab of tabs"
        class="item"
        [class.active]="tab.active"
        (click)="setActive(tab)">
        {{ tab.title }}
    </a>
</div>
<ng-content></ng-content>
```

让我们分解一下实现，以便了解它引入的新概念。

### ContentTabsetComponent @Component 装饰器

@Component 部分没有太多新想法。我们将 <tabs> 用作选择器。

模板本身使用 ngFor 遍历标签页，如果标签的 active 标志设置为 true，它将向渲染标签的 <a> 元素添加 active CSS 类。

我们还指定在初始 div 之后、即 ng-content 所在位置渲染标签页本身。

### ContentTabsetComponent 类

现在让我们将注意力转向 ContentTabsetComponent 类。这里看到的第一个新想法是，ContentTabsetComponent 类实现了 AfterContentInit。这个生命周期钩子会告诉 Angular，一旦子指令的内容被初始化，就调用我们类的一个方法（ngAfterContentInit）。

### ContentTabsetComponent ContentChildren 和 QueryList

接下来我们要做的是声明 tabs 属性，它将保存我们在 ContentTabsetComponent 内部声明的每个 ContentTabsetComponent 组件。请注意，我们没有将此列表声明为 ContentTabsetComponents 的数组，而是使用 QueryList 类，并传递泛型 ContentTabsetComponent。这是为什么呢？

QueryList 是 Angular 提供的一个类，当我们将 QueryList 与 ContentChildren 一起使用时，Angular 会用与查询匹配的组件填充它，并在应用程序状态发生变化时保持项目更新。

但是，QueryList 需要 ContentChildren 来填充它，所以让我们现在来看看它。

在 tabs 实例变量上，我们添加 @ContentChildren(Tab) 装饰器。这个装饰器会告诉 Angular 将所有直接子指令（ContentTabsetComponent 类型）注入到 tabs 参数中。然后我们将其分配给组件的 tabs 属性。这样一来，我们现在可以访问所有子 ContentTabsetComponent 组件了。

### 初始化 ContentTabsetComponent

当此组件初始化时，我们希望使第一个标签页处于活动状态。为此，我们使用 ngAfterContentInit 函数（由 AfterContentInit 钩子描述）。请注意，我们使用 this.tabs.toArray() 将 Angular 的 QueryList 转换为原生 TypeScript 数组。

### ContentTabsetComponent setActive

最后我们定义一个 setActive 方法。当我们在模板中点击一个标签页时会使用此方法，例如使用 (click)="setActive(tab)"。该函数会遍历所有标签页，将它们的 active 属性设置为 false。然后我们将点击的标签页设置为活动状态。

## 使用 ContentTabsetComponent

现在下一步是编写使用我们创建的两个组件的应用程序组件。以下是编写组件的方法：

code/advanced-components/src/app/tabs/content-tabs-demo/content-tabs-demo.component.ts

```
import { Component, OnInit } from '@angular/core';

@Component({
  selector: 'app-content-tabs-demo',
  templateUrl: './content-tabs-demo.component.html'
})
export class ContentTabsDemoComponent implements OnInit {
  tabs: any;

  constructor() { }

  ngOnInit() {
    this.tabs = [
      { title: 'About', content: 'This is the About tab' },
      { title: 'Blog', content: 'This is our blog' },
      { title: 'Contact us', content: 'Contact us here' },
    ];
  }
}
```

和模板：

code/advanced-components/src/app/tabs/content-tabs-demo/content-tabs-demo.component.html

```
<tabset>
  <tab title="First tab">
    Lorem ipsum dolor sit amet, consectetuer adipiscing elit.
    Quibusdam magni quia ut harum facilis, ullam deleniti porro
    diginissimos quasi at molestiae sapiente ratus, neque voluptatum
    ad consequuntur cupiditate nemo sunt.
  </tab>

  <tab
    *ngFor="let tab of tabs"
    [title]="tab.title">
    {{ tab.content }}
  </tab>
13 <tab>
14 </tabset>
```

我们声明使用 tabs-sample-app 作为组件的选择器，并使用 ContentTabsetComponent 和 ContentTabComponent 组件。

在模板中，我们先创建一个 ContentTabsetComponent，添加一个静态标签页（First tab），然后从组件控制器类的 tabs 属性添加几个标签页，以说明如何动态渲染标签页。

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_532_0.png)

标签页应用程序

## 生命周期钩子

生命周期钩子是 Angular 允许你在指令或组件生命周期的每个步骤之前或之后添加代码的方式。

Angular 提供的钩子列表如下：

- OnInit
- OnDestroy
- DoCheck
- OnChanges
- AfterContentInit
- AfterContentChecked
- AfterViewInit
- AfterViewChecked

使用这些钩子都遵循类似的模式：

为了接收这些事件的通知，你

1. 声明你的指令或组件类实现该接口，然后
2. 声明钩子的 ng 方法（例如 ngOnInit）

每个方法名都是 ng 加上钩子的名称。例如，对于 OnInit 我们声明方法 ngOnInit，对于 AfterContentInit 我们声明 ngAfterContentInit，以此类推。

当 Angular 知道组件实现了这些函数时，它会在适当的时候调用它们。

让我们逐个查看每个钩子以及何时使用每个钩子。

实际上，类并不强制实现接口，你可以只创建钩子的方法。但这被认为是良好实践，并带来强类型和编辑器工具等好处。

32https://angular.io/docs/ts/latest/guide/lifecycle-hooks.html

## OnInit 和 OnDestroy

当你的指令属性已初始化且任何子指令属性尚未初始化之前，会调用 OnInit 钩子。

