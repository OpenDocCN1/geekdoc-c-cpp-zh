

```
33   }
34   ],
35   declarations: []
36 })
37 export class AnalyticsDemoModule {}
```

这里在 providers 中我们使用如下语法：

```
providers: [
  { provide: AnalyticsService, useFactory: () => ... }
]
```

useFactory 接受一个函数，该函数返回的任何内容都会被注入。

还要注意，我们提供了 AnalyticsService。同样，当我们以这种方式使用 provide 时，我们使用类 AnalyticsService 作为要注入内容的识别标记。（如果你想让人困惑，可以使用一个完全独立的类，或者不那么令人困惑地，使用一个字符串。）

在 useFactory 中，我们创建了一个具有一个函数 recordEvent 的 AnalyticsImplementation 对象。recordEvent 是我们理论上可以配置记录事件时发生什么的地方。同样，在实际应用中，这可能会将事件发送到 Google Analytics 或自定义事件日志软件。

最后，我们实例化我们的 AnalyticsService 并返回它。

## 工厂依赖

使用工厂是创建可注入对象最强大的方式，因为我们可以在工厂函数中做任何想做的事情。有时我们的工厂函数会有自己的依赖项。

假设我们想要配置我们的 AnalyticsImplementation 以向特定 URL 发出 HTTP 请求。为此，我们需要：

- Angular HttpClient 客户端和
- 我们的 API_URL 值

我们可以这样设置：

code/dependency-injection/src/app/analytics-demo/analytics-demo.module.ts

```
import { NgModule } from "@angular/core";
import { CommonModule } from "@angular/common";
import { Metric, AnalyticsImplementation } from "./analytics-demo.interface";
import { AnalyticsService } from "./services/analytics.service";

// added this -->
import { HttpClientModule, HttpClient } from "@angular/common/http";

@NgModule({
  imports: [
    CommonModule,
    HttpClientModule // <-- added
  ],
  providers: [
    // add our API_URL provider
    { provide: "API_URL", useValue: "http://devserver.com" },
    {
      provide: AnalyticsService,
      // add our 'deps' to specify the factory dependencies
      deps: [HttpClient, "API_URL"],
      // notice we've added arguments here
      // the order matches the deps order
      useFactory: (http: HttpClient, apiUrl: string) => {
        // create an implementation that will log the event
        const loggingImplementation: AnalyticsImplementation = {
          recordEvent: (metric: Metric) => {
            console.log("The metric is: ", metric);
            console.log("Sending to: ", apiUrl);
            // ... You'd send the metric using http here ...
          }
        };
        // create our new 'AnalyticsService' with the implementation
        return new AnalyticsService(loggingImplementation);
      }
    },
  ],
  declarations: []
})
export class AnalyticsDemoModule {}
```

在这里，我们在 ES6 导入中（这使得类常量可用）和 NgModule 导入中（这使得它可用于依赖注入）都导入了 HttpClientModule。

我们添加了一个 API_URL 提供者，就像上面所做的那样。然后在我们的 AnalyticsService 提供者中，我们添加了一个新键：deps。deps 是注入标记的数组，这些标记将被解析并作为参数传递给工厂函数。

## 应用中的依赖注入

回顾一下，在编写应用程序时，为了执行注入，我们需要采取三个步骤：

- 1. 创建依赖项（例如服务类）
- 2. 配置注入（即在我们的 NgModule 中向 Angular 注册注入）
- 3. 在接收组件上声明依赖项

我们要做的第一件事是创建服务类，即公开我们想要使用的某些行为的类。这将被称为可注入对象，因为它是我们的组件将通过注入接收的东西。

术语提醒：提供者提供（创建、实例化等）可注入对象（你想要的东西）。在 Angular 中，当你想要访问可注入对象时，你将依赖项注入到函数（通常是构造函数）中，Angular 的依赖注入框架会定位它并将其提供给你。

可以看到，依赖注入提供了一种在应用程序中管理依赖项的强大方式。

## 更多资源

- Angular 官方 DI 文档
- Victor Savkin 对比 Angular 1 与 Angular 2 中的 DI

## HTTP

### 简介

Angular 自带自己的 HTTP 库，我们可以使用它来调用外部 API。

当我们向外部服务器发出调用时，我们希望用户能够继续与页面交互。也就是说，我们不希望页面在 HTTP 请求从外部服务器返回之前冻结。为了实现这一效果，我们的 HTTP 请求是异步的。

从历史上看，处理异步代码比处理同步代码更棘手。在 JavaScript 中，处理异步代码通常有三种方法：

- 1. 回调
- 2. Promise
- 3. Observable

在 Angular 中，处理异步代码的首选方法是使用 Observable，因此我们将在本章中介绍它。

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_235_0.png)

> 关于 RxJS 和 Observable 有一整章内容：在本章中，我们将使用 Observable 而不会对其进行太多解释。如果你是从本章开始阅读本书，你应该知道关于 Observable 有一整章内容，会更详细地介绍 RxJS。

在本章中，我们将：

- 1. 展示 HttpClient 的基本示例
- 2. 创建一个 YouTube 输入即搜索组件
- 3. 讨论 HttpClient 库的 API 详细信息

> 示例代码 本章示例的完整代码可以在示例代码的 http 文件夹中找到。该文件夹包含一个 README.md，其中提供了构建和运行项目的说明。在阅读本章时尝试运行代码，并随意进行实验，以更深入地了解其工作原理。

## 使用 @angular/common/http

在 Angular 中，HTTP 已经被拆分为一个单独的模块。这意味着要使用它，你需要从 @angular/common/http 导入常量。例如，我们可以这样从 @angular/common/http 导入常量：

```
import {
  // The NgModule for using @angular/common/http
  HttpClientModule,

  // the class constants
  HttpClient
} from '@angular/common/http';
```

### 从 @angular/common/http 导入

在我们的 app.module.ts 中，我们将导入 HttpClientModule，它是一个方便的模块集合。

code/http/src/app/app.module.ts

```
import { BrowserModule } from '@angular/platform-browser';
import { NgModule } from '@angular/core';
import { FormsModule } from '@angular/forms';
import { HttpClientModule } from '@angular/common/http';
```

在我们的 NgModule 中，我们将 HttpClientModule 添加到导入列表中。其效果是我们将能够将 HttpClient（以及一些其他模块）注入到我们的组件中。

code/http/src/app/app.module.ts

```
@NgModule({
  declarations: [
    AppComponent,
    SimpleHttpComponent,
    MoreHttpRequestsComponent,
    YouTubeSearchComponent,
    SearchResultComponent,
    SearchBoxComponent
  ],
  imports: [
    BrowserModule,
    FormsModule,
    HttpClientModule // <-- right here
  ],
  providers: [YouTubeSearchInjectables],
  bootstrap: [AppComponent]
})
export class AppModule {}
```

> 请注意，我们在 declarations 中有自定义组件，还有一个自定义提供者。我们将在本章后面讨论这些内容。

现在我们可以将 HttpClient 服务注入到我们的组件中（或任何使用依赖注入的地方）。

```
class MyFooComponent {
  constructor(public http: HttpClient) {
  }

  makeRequest(): void {
    // do something with this.http ...
  }
}
```

### 基本请求

我们要做的第一件事是向 jsonplaceholder API^10 发出一个简单的 GET 请求。

我们将要做的是：

- 1. 有一个调用 makeRequest 的按钮
- 2. makeRequest 将调用 http 库对我们的 API 执行 GET 请求
- 3. 当请求返回时，我们将用数据的结果更新 this.data，这些数据将在视图中呈现。

这是我们示例的截图：

### 基本请求

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_238_0.png)

基本请求

10 https://jsonplaceholder.typicode.com

