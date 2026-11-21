

## 关于页面

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_684_0.png)

关于页面的 ng1 和 ng2 组件

我们还将在关于页面中使用 ng1 来处理路由和页眉。不过，在关于页面中，我们将用一个 ng2 组件（即 AddPinComponent）替换整个表单。

还记得吗，该表单会向 PinsService 添加一个新 pin，因此在这个示例中，我们需要想办法让 (ng1) PinsService 对 (ng2) AddPinComponent 可用。

另外，请记住，当添加新 pin 时，应用程序应重定向到主页。不过，要更改路由，我们需要在 AddPinComponent (ng2) 中使用 ui-router $state 服务 (ng1)。因此，我们还需要确保 $state 服务也可以在 AddPinComponent 中使用。

### 服务

到目前为止，我们已经讨论过两个将升级到 ng2 的 ng1 服务：

- PinsService and
- $state

我们还想探讨如何将一个 ng2 服务“降级”以供 ng1 使用。为此，本章后面我们将在 TypeScript/ng2 中创建一个 AnalyticsService，并与 ng1 共享。

### 清点

因此，回顾一下，我们将“交叉暴露”以下内容：

- 将 ng2 PinControlsComponent 降级到 ng1（用于 fav 按钮）
- 将 ng2 AddPinComponent 降级到 ng1（用于添加 pin 页面）
- 将 ng2 AnalyticsService 降级到 ng1（用于记录事件）
- 将 ng1 PinsService 升级到 ng2（用于添加新 pin）
- 将 ng1 $state 服务升级到 ng2（用于控制路由）

### 小插曲：类型文件

TypeScript 的一大优点是编译时类型检查。但是，如果你正在构建混合应用，我猜你有大量未类型化的 JavaScript 代码需要集成到这个项目中。

当你尝试从 TypeScript 使用 JavaScript 代码时，可能会遇到编译器错误，因为编译器不知道你的 JavaScript 对象的结构。你可以尝试将所有内容强制转换为 <any>，但这很丑陋且容易出错。

更好的解决方案是，为 TypeScript 编译器提供自定义类型装饰器。这样编译器就能强制执行你的 JavaScript 代码的类型。

例如，还记得我们在 ng1 应用的 makeNewPin 中是如何创建 pin 对象的吗？

```
code/upgrade/ng1/js/app.js

67 var makeNewPin = function() {
68 return {
69 "title": "Steampunk Cat",
70 "description": "A cat wearing goggles",
71 "user_name": "me",
72 "avatar_src": "images/avatars/me.jpg",
73 "src": "images/pins/cat.jpg",
74 "url": "http://cats.com",
75 "faved": false,
76 "id": Math.floor(Math.random() * 10000).toString()
77 }
78 }
79
80 ctrl.newPin = makeNewPin();
```

如果我们能告诉编译器这些对象的结构，而不必到处使用 any，那将很不错。

此外，我们将在 Angular / TypeScript 中使用 ui-router $state 服务，并且还需要告诉编译器那里有哪些可用函数。

因此，虽然提供 TypeScript 自定义类型定义是一项 TypeScript（而非 Angular 特定）的琐事，但我们仍然需要去做。而且很多人还没有做这件事，因为在出版时 TypeScript 相对较新。

因此，在本节中，我想带你了解如何在 TypeScript 中处理自定义类型定义。

> 如果你已经熟悉如何创建和使用 TypeScript 类型定义文件，可以安全地跳过本节。

### 类型文件

在 TypeScript 中，我们可以通过编写类型定义文件来描述代码的结构。类型定义文件通常以 .d.ts 为扩展名。

通常，当你编写 TypeScript 代码时，不需要编写 .d.ts，因为你的 TypeScript 代码本身包含类型。当我们有一些外部 JavaScript 代码，想要事后为其添加类型时，才会编写 .d.ts 文件。

例如，在描述我们的 pin 对象时，我们可以像这样为其编写一个接口：

```
code/upgrade/hybrid/src/js/app.ts

interface Pin {
  title: string;
  description: string;
  user_name: string;
  avatar_src: string;
  src: string;
  url: string;
  faved: boolean;
  id: string;
}
```

请注意，我们不是在声明一个类，也不是在创建一个实例。相反，我们正在定义接口的形状（类型）。

为了使用 .d.ts 文件，你需要告诉 TypeScript 编译器它们在哪里。最简单的方法是在 typings.d.ts 中添加一个引用。例如，在 typings.d.ts 中我们会添加这个：

```
/// <reference path="./js/app.d.ts" />
```

我们稍后会编写 app.d.ts。首先，让我们探索一个用于帮助处理第三方 TypeScript 定义文件的工具：typings。

### 带有 @types 的第三方库

TypeScript 允许通过 NPM 加载第三方类型。

我们将在应用中使用 angular-ui-router，因此让我们安装 angular-ui-router 的类型定义。要完成此设置，我们只需安装 @types/angular-ui-router 包。

```
npm install @types/angular-ui-router --save
```

现在，默认情况下，TypeScript 将从 node_modules/@types/ 目录读取类型。我们稍后将看看如何在代码中使用这些类型。

### 自定义类型文件

能够使用第三方类型文件很棒，但会有类型文件不存在的情况：尤其是在我们自己的代码中。

通常，当我们编写自定义类型文件时，我们会将文件与相应的 JavaScript 代码放在一起。所以让我们创建文件 js/app.d.ts：

```
code/upgrade/hybrid/src/js/app.d.ts
interface Pin {
  title: string;
  description: string;
  user_name: string;
  avatar_src: string;
  src: string;
  url: string;
  faved: boolean;
  id: string;
}

interface PinsService {
  pins(): Promise<Pin[]>;
  addPin(pin: Pin): Promise<any>;
}
```

在这里，我们正在进行“环境声明”，其思想是我们正在定义一个并非源自 TypeScript 文件的变量。在这种情况下，我们正在定义两个接口：

- Pin
- PinsService

Pin 接口描述了 pin 对象的键和值类型。

PinsService 接口描述了我们 PinsService 上两个方法的类型。

- pins() 返回一个 Pins 数组的 Promise
- addPin() 接受一个 Pin 作为参数并返回一个 Promise

### 了解更多关于编写类型定义文件

如果你想了解更多关于编写 .d.ts 文件的信息，请查看这些有用的链接：

- TypeScript 手册：使用其他 JavaScript 库
- TypeScript 手册：编写定义文件
- 快速提示：TypeScript declare 关键字

现在我们已经设置好这个文件，TypeScript 将知道我们代码中的 Pin 和 PinsService 类型。

### 编写 ng2 PinControlsComponent

既然我们已经搞清楚了类型定义，让我们把注意力重新放回混合应用上。

我们要做的第一件事是编写 ng2 PinControlsComponent。这将是一个嵌套在 ng1 指令中的 ng2 组件。PinControlsComponent 显示 fav 心形图标并切换 pin 的 fav 状态。

接下来，让我们编写我们的组件：

```
code/upgrade/hybrid/src/app/pin-controls/pin-controls.component.ts

import {
  Component,
  Input,
  Output,
  EventEmitter
} from "@angular/core";

@Component({
  selector: 'pin-controls',
  templateUrl: './pin-controls.component.html',
  styleUrls: ['./pin-controls.component.css']
})
export class PinControlsComponent {
  @Input() pin: Pin;
  @Output() faded: EventEmitter<Pin> = new EventEmitter<Pin>();

  toggleFav(): void {
    this.faded.emit(this.pin);
  }
}
```

请注意，这里我们将匹配元素 pin-controls。

我们的模板与 ng1 版本非常相似，只是我们使用了 ng2 模板语法来处理 (click) 和 *ngIf。

现在是组件定义类：

```
code/upgrade/hybrid/src/app/pin-controls/pin-controls.component.html

<div class="controls">
  <div class="heart">
    <a (click)="toggleFav()">
      <img src="assets/images/icons/Heart-Empty.png" *ngIf="!pin.faved" />
      <img src="assets/images/icons/Heart-Red.png" *ngIf="pin.faved" />
    </a>
  </div>
</div>
```

请注意，与在 @Component 装饰器中指定输入和输出不同，在这里我们直接使用 @Input 注释类上的属性。

