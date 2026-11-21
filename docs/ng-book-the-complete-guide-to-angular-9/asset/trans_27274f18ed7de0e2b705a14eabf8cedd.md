

```
// Angular will inject the singleton instance of 'UserService' here.
// We set it as a property with 'private'.
constructor(private userService: UserService) {
// empty because we don't have to do anything else!
}

// below is the same...
signIn(): void {
// when we sign in, set the user
// this mimics filling out a login form
this.userService.setUser({
name: 'Nate Murray'
});

// now **read** the user name from the service
this.userName = this.userService.getUser().name;
console.log('User name is: ', this.userName);
}
```

请注意，在上面的构造函数中，我们将 userService: UserService 作为参数传递给了 UserDemoComponent。当此组件在我们的页面上创建时，**Angular 将解析并注入 UserService 单例**。此举的好处在于，由于 Angular 正在管理该实例，我们无需亲自处理。每个注入 UserService 的类都将接收到同一个单例。

## 提供程序是关键

需要知道的是，当我们将 UserService 放在 UserDemoComponent 的构造函数中时，Angular 知道要注入什么（以及如何注入）**因为我们在 NgModule 的 providers 键中列出了 UserService**。

它不会注入任意类。要使依赖注入（DI）工作，你**必须**配置一个 NgModule。

我们一直在讨论单例服务，但我们可以以许多其他方式注入内容。让我们来看看。

### 提供程序

在 Angular 中，我们可以通过多种方式配置注入依赖项的解析。例如，我们可以：

- 注入一个类的（单例）实例（如我们所见）
- 注入一个值
- 调用任何函数并注入该函数的返回值

让我们详细了解如何创建每一个：

### 使用类

如我们所讨论的，注入类的单例实例可能是最常见的注入类型。

当我们像这样将类本身放入 providers 列表中时：

```
providers: [UserService];
```

这告诉 Angular，每当注入 UserService 时，我们都希望提供 UserService 的单例实例。由于这种模式非常常见，单独的类实际上是以下等效配置的简写表示法：

```
providers: [{ provide: UserService, useClass: UserService }];
```

值得注意的是，带有 provide 的对象配置包含两个键，provide 是我们用来标识注入的令牌，而第二个 useClass 是注入的方式和内容。

在这里，我们将 UserService 类映射到 UserService 令牌。在这种情况下，类名和令牌匹配。这是常见情况，但请注意，令牌和注入的内容不需要具有相同的名称。

如我们上面所见，在这种情况下，注入器会在幕后创建一个单例，并且每次我们注入它时都会返回同一个实例。当然，第一次注入时，单例尚未实例化，因此在首次创建 UserService 实例时，DI 系统会触发类构造函数方法。

### 使用值

使用 DI 的另一种方式是提供一个值，很像我们可能会使用全局常量。例如，我们可能会根据环境配置 API 端点 URL。

为此，在我们的 NgModule providers 中，我们使用 useValue 键：

```
providers: [{ provide: "API_URL", useValue: "http://my.api.com/v1" }];
```

上面，对于 provide 令牌，我们使用的是字符串 API_URL。如果我们为 provide 值使用字符串，Angular 无法通过类型推断我们正在解析哪个依赖项。例如，我们不能写：

```
// doesn't work - anti-example
export class AnalyticsDemoComponent {
  constructor(@apiUrl: "API_URL") {
    // <--- this isn't a type, just a string
    // ---- this isn't a type, just a string
    // if we put 'string' that is ambiguous
  }
}
```

那我们能做什么呢？在这种情况下，我们将使用 @Inject() 装饰器，如下所示：

```
import { Inject } from "@angular/core";
export class AnalyticsDemoComponent {
  constructor(@Inject("API_URL") apiUrl: string) {
    // works! do something w/ apiUrl
  }
}
```

现在我们知道如何使用 useValue 处理简单值，以及如何使用 useClass 处理单例类，我们准备好讨论更高级的情况了：使用工厂编写可配置服务。

### 可配置服务

在 UserService 的情况下，构造函数不需要任何参数。但是，如果服务的构造函数需要参数会怎样呢？我们可以通过使用工厂来实现这一点，工厂是一个在注入时可以返回任何对象的函数。

例如，假设我们正在编写一个用于记录用户分析（即，记录用户在页面上执行的操作事件）的库。在这种情况下，我们希望有一个 AnalyticsService，但有个条件：AnalyticsService 应该定义记录事件的接口，但不定义处理事件的实现。

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_228_0.png)

### 在事件上跟踪分析

例如，我们的用户可能希望使用 Google Analytics 记录这些指标，或者他们可能希望使用 Optimizely 或其他内部解决方案。让我们编写一个可注入的 AnalyticsService，它可以接受实现配置。

首先，几个定义。让我们定义一个 Metric：

```
code/dependency-injection/src/app/analytics-demo/analytics-demo.interface.ts

export interface Metric {
  eventName: string;
  scope: string;
}
```

Metric 将存储 eventName 和 scope。例如，当用户 nate 登录时，eventName 可以是 loggedIn，而 scope 将是 nate。

```
// just an example
let metric: Metric = {
  eventName: "loggedIn",
  scope: "nate"
};
```

理论上，我们可以通过统计 eventName 为 loggedIn 的事件数量来计算用户登录次数，并通过统计用户 nate 的 loggedIn 事件来计算特定用户 nate 登录的次数。

我们还需要定义分析实现的样子：

```
code/dependency-injection/src/app/analytics-demo/analytics-demo.interface.ts

export interface AnalyticsImplementation {
  recordEvent(metric: Metric): void;
}
```

在这里，我们定义了一个 AnalyticsImplementation 接口，它具有一个函数：recordEvent，它接受一个 Metric 作为参数。

现在让我们定义 AnalyticsService：

```
code/dependency-injection/src/app/services/analytics.service.ts

import { Injectable } from '@angular/core';
import {
  Metric,
  AnalyticsImplementation
} from './../../analytics-demo/analytics-demo.interface';

@Injectable()
export class AnalyticsService {
  constructor(private implementation: AnalyticsImplementation) {
  }

  record(metric: Metric): void {
    this.implementation.recordEvent(metric);
  }
}
```

如上，我们的 AnalyticsService 定义了一个方法：record，它接受一个 Metric 并将其传递给实现。

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_230_0.png)

当然，这个 AnalyticsService 有点简单，在这种情况下，我们可能不需要这种间接层。但是，同样的模式可以用于更高级的 AnalyticsService 的情况。例如，我们可以添加中间件或向多个实现广播。

注意它的构造函数方法接受一个参数吗？如果我们尝试使用“常规”的 useClass 注入机制，我们会在浏览器中看到类似这样的错误：

> 无法解析 AnalyticsService 的所有参数。

这是因为我们没有为构造函数提供注入器所需的实现。为了解决这个问题，我们需要将提供程序配置为使用工厂。

### 使用工厂

因此，要使用我们的 AnalyticsService，我们需要：

- 创建一个符合 AnalyticsImplementation 的实现，以及
- 使用 useFactory 将其添加到 providers 中

具体做法如下：

```
code/dependency-injection/src/app/analytics-demo/analytics-demo.module.1.ts

import { NgModule } from '@angular/core';
import { CommonModule } from '@angular/common';
import {
  Metric,
  AnalyticsImplementation
} from './analytics-demo.interface';
import { AnalyticsService } from './services/analytics.service';

@NgModule({
  imports: [
    CommonModule
  ],
  providers: [
    {
    // 'AnalyticsService' is the _token_ we use to inject
    // note, the token is the class, but it's just used as an identifier!
    provide: AnalyticsService,
    // useFactory is a function - whatever is returned from this function
    // will be injected
    useFactory() {
      // create an implementation that will log the event
      const loggingImplementation: AnalyticsImplementation = {
        recordEvent: (metric: Metric): void => {
          console.log('The metric is:', metric);
        },
      };

      // create our new 'AnalyticsService' with the implementation
      return new AnalyticsService(loggingImplementation);
    }
  ]
})
```

