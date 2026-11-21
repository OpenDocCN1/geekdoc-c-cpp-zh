

```
code/dependency-injection/src/app/price-service-demo/product.spec.ts
import { Product } from './product.model';
import { MockPriceService } from './price.service.mock';
describe('Product', () => {
  let product;

  beforeEach(() => {
    const service = new MockPriceService();
    product = new Product(service, 11.00);
  });

describe('price', () => {
  it('is calculated based on the basePrice and the state', () => {
    expect(product.totalPrice('FL')).toBe(11.66);
  });
});
});
```

我们还获得了额外的好处，即有信心我们正在孤立地测试 Product 类。也就是说，我们确保我们的类与一个可预测的依赖项一起工作。

虽然可预测性很好，但每次想要一个新 Product 时都要传递服务的具体实现，这有点麻烦。幸运的是，Angular 的 DI 库也能帮我们解决这个问题。下文将详细介绍。

在 Angular 的 DI 系统中，我们不是直接导入并创建类的新实例，而是会：

- 将“依赖项”注册到 Angular
- 描述如何注入依赖项
- 注入依赖项

这种模式的一个好处是，依赖项的实现可以在运行时替换（如上面的模拟示例所示）。但另一个显著的好处是，我们可以配置如何创建依赖项。

也就是说，在程序范围的服务中，我们通常希望只有一个实例，即单例。使用 DI，我们可以轻松配置单例。

DI 的第三个用例是用于配置或环境特定的变量。例如，我们可能会定义一个“常量” API_URL，但在生产环境和开发环境中注入不同的值。

让我们学习如何创建自己的服务以及注入它们的不同方式。

## 依赖注入部分

要注册一个依赖项，我们必须将其**绑定**到能够**标识该依赖项**的某个东西上。这种标识称为依赖项**令牌**。例如，如果我们想注册 API 的 URL，可以使用字符串 `API_URL` 作为令牌。同样，如果我们注册一个类，可以使用类本身作为其**令牌**，如下文所示。

Angular 中的依赖注入包含三个部分：

- **提供者**（通常也称为绑定）将 _令牌_（可以是字符串或类）映射到依赖项列表。它告诉 Angular 如何根据令牌创建对象。
- **注入器** 保存一组绑定，负责解析依赖项并在创建对象时将其注入
- **依赖项** 是被注入的内容

我们可以将每个部分的角色理解为下图所示：

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_219_0.png)

思考这个问题的一种方式是，当我们配置 DI 时，我们指定**注入什么**以及**如何解析**。

## 使用 Injector 进行实验

在上面的 Product 和 PriceService 示例中，我们使用 new 运算符**手动**创建了 PriceService。这模拟了 Angular 本身所做的操作。

Angular 使用一个 *注入器* 来**解析**依赖项并**创建实例**。这在幕后为我们完成，但作为练习，探索正在发生的事情很有用。手动使用注入器可以启发我们，因为我们可以看到 Angular 在幕后为我们做了什么。

让我们在组件中**手动使用注入器**来解析和创建服务。（在手动解析依赖项后，我们将展示注入依赖项的典型、简单方法。）

服务的常见用例之一是拥有一个“全局”单例对象。例如，我们可能有一个 UserService，其中包含当前登录用户的信息。许多不同的组件都希望基于当前用户进行逻辑处理，因此这是服务的一个很好用例。

下面是一个基本的 UserService，它将用户对象作为属性存储：

```
code/dependency-injection/src/app/services/user.service.ts
import { Injectable } from '@angular/core';

@Injectable()
export class UserService {
  user: any;

  setUser(newUser) {
    this.user = newUser;
  }

  getUser(): any {
    return this.user;
  }
}
```

假设我们想创建一个玩具登录表单：

```
code/dependency-injection/src/app/user-demo/user-demo.component.html
1 <div>
2
3 *<p
4 *ngIf="userName"
5 class="welcome">
6 Welcome: {{ userName }}!
7 </p>
8 <button
9 (click)="signIn()"
10 class="ui button"
11 >Sign In
12 </button>
13 </div>
```

上面，我们点击“Sign In”按钮来调用 signIn() 函数（我们稍后将定义它）。如果我们有 userName，将显示问候语。

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_221_0.png)

## 简单的登录按钮

现在让我们通过直接使用注入器在组件中实现此功能。

## code/dependency-injection/src/app/user-demo/user-demo.injector.component.ts

```
import {
  Component,
  ReflectiveInjector
} from '@angular/core';

import { UserService } from './../services/user.service';

@Component({
  selector: 'app-injector-demo',
  templateUrl: './user-demo.component.html',
  styleUrls: ['./user-demo.component.css']
})
export class UserDemoInjectorComponent {
  userName: string;
  userService: UserService;

  constructor() {
    // Create an _injector_ and ask for it to resolve and create a UserService
    const injector = any ReflectiveInjector.resolveAndCreate([UserService]);

    // // use the injector to **get the instance** of the UserService
    this.userService = injector.get(UserService);
  }

  signIn(): void {
    // when we sign in, set the user
    // this mimics filling out a login form
    this.userService.setUser({
      name: 'Nate Murray'
    });
  }

  // now **read** the user name from the service
  this.userName = this.userService.getUser().name;
  console.log('User name is: ', this.userName);
}
```

这是一个基本组件：我们有一个选择器、模板和 CSS。请注意，我们有两个属性：userName，它保存当前登录用户的名称；userService，它保存对 UserService 的引用。

在组件的构造函数中，我们使用 ReflectiveInjector 的一个名为 resolveAndCreate 的静态方法。该方法负责创建一个新的注入器。我们传入的参数是一个数组，包含我们希望这个新注入器知道的所有可注入内容。在我们的例子中，我们只是希望它了解 UserService 可注入内容。

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_223_0.png)

ReflectiveInjector 是 Injector 的一个具体实现，它使用反射来查找正确的参数类型。虽然可能存在其他注入器，但 ReflectiveInjector 是我们在大多数应用中将使用的“正常”注入器。

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_223_1.png)

已登录

## 使用 NgModule 提供依赖项

虽然直接查看注入器是如何创建的很有趣，但这不是我们使用注入的典型方式。相反，我们通常会做的是

- 使用 NgModule 注册我们要注入的内容——这些称为 providers
- 使用装饰器（通常在构造函数上）来指定我们要注入的内容

通过这两个步骤，Angular 将管理创建注入器和解析依赖项。

让我们将 UserService 转换为整个应用中可作为单例注入的服务。首先，我们将把它添加到 NgModule 的 providers 键中：

```
code/dependency-injection/src/app/user-demo/user-demo.module.ts

import { NgModule } from '@angular/core';
import { CommonModule } from '@angular/common';

// imported here
import { UserService } from './services/user.service';

@NgModule({
  imports: [
    CommonModule
  ],
  providers: [
    UserService // <-- added right here
  ],
  declarations: []
})
export class UserDemoModule { }
```

现在我们可以这样将 UserService 注入到组件中：

```
code/dependency-injection/src/app/user-demo/user-demo.component.ts

import { Component, OnInit } from '@angular/core';
import { UserService } from './services/user.service';

@Component({
  selector: 'app-user-demo',
  templateUrl: './user-demo.component.html',
  styleUrls: ['./user-demo.component.css']
})
export class UserDemoComponent {
  userName: string;
  // removed 'userService' because of constructor shorthand below
```

