

autoWatch: true,
browsers: ['Chrome'],
singleRun: false
};
if (process.env.TRAVIS) {
  configuration.customLaunchers = {
    Chrome_travis_ci: {
      base: 'Chrome',
      flags: ['--no-sandbox']
    }
  };
  configuration.browsers = ['Chrome_travis_ci'];
}
config.set(configuration);
});

目前不用太担心这个文件的内容，只需记住关于它的几点：

- 将 PhantomJS 设置为目标测试浏览器；
- 使用 Jasmine karma 框架进行测试；
- 使用名为 test.bundle.js 的 WebPack 包，它基本上封装了我们所有的测试和应用代码；

下一步是创建一个新的 test 文件夹来存放我们的测试文件。

```
mkdir test
```

## 测试服务和 HTTP

Angular 中的服务最初只是普通类。从某种意义上说，这使得我们的服务易于测试，因为有时我们可以直接测试它们，而无需使用 Angular。

Karma 配置完成后，让我们开始测试 SpotifyService 类。如果我们记得，这个服务通过与 Spotify API 交互来检索专辑、曲目和艺术家信息。

在 test 文件夹内，让我们创建一个 service 子文件夹，所有服务测试都将放在那里。最后，让我们在其中创建第一个测试文件，名为 spotify.service.spec.ts。

现在我们可以开始组装这个测试文件了。首先要做的是从 @angular/core/Testing 包导入测试辅助工具：

```
code/routes/music/src/app/spotify.service.spec.ts

1 import { inject, fakeAsync, tick, TestBed } from "@angular/core/testing";
```

接下来，我们将导入另外几个类：

```
code/routes/music/src/app/spotify.service.spec.ts

2 import {
3   HttpTestingController,
4   HttpClientTestingModule
5 } from "@angular/common/http/testing";
6 import {
7   HttpClient,
8   HttpBackend,
9   HttpRequest,
10  HttpResponse,
11  HttpHandler
12 } from "@angular/common/http";
```

由于我们的服务使用 HTTP 请求，我们将从 @angular/common/http/testing 包导入 HttpTestingController 类。这个类将帮助我们设置期望并验证 HTTP 请求。

我们需要导入的最后一件事是我们要测试的类：

```
code/routes/music/src/app/spotify.service.spec.ts

14 import { SpotifyService } from "./spotify.service";
```

## HTTP 注意事项

我们现在就可以开始编写测试，但在每次测试执行期间，我们都会调用并访问 Spotify 服务器。这远非理想，原因有二：

- HTTP 请求相对较慢，随着我们的测试套件增长，我们会发现运行所有测试所需的时间越来越长。
- Spotify 的 API 有配额，如果我们整个团队都在运行测试，我们可能会不必要地耗尽 API 调用资源。
- 如果我们离线，或者 Spotify 停机或无法访问，我们的测试就会开始失败，即使我们的代码在技术上是正确的。

编写单元测试时，这是一个很好的提示：在测试前隔离一切你无法控制的东西。

在我们的例子中，这个部分就是 Spotify 服务。解决方案是，我们将用表现类似但 **不会访问真实 Spotify 服务器** 的东西来替换 HTTP 请求。

在测试领域，这被称为对依赖进行 **模拟**。有时也被称为对依赖进行 **存根**。

> 你可以阅读这篇文章来了解 Mocks 和 Stubs 之间的区别：Mocks are not Stubs 136

让我们假设我们正在编写依赖于给定 Car 类的代码。

这个类有一堆方法：你可以启动一个汽车实例，停止它，停放它，并获取该汽车的 getSpeed。

让我们看看如何使用存根和模拟来编写依赖于此类的测试。

## 存根

存根是我们即时创建的对象，具有依赖项的一部分行为。

让我们编写一个仅与类的 start 方法交互的测试。

你可以即时创建该 Car 类的存根，并将其注入到你正在测试的类中：

```
describe("Speedtrap", function() {
  it("tickets a car at more than 60mph", function() {
    var stubCar = {
      getSpeed: function() {
        return 61;
      }
    };

    var speedTrap = new SpeedTrap(stubCar);
    speedTrap.ticketCount = 0;
    speedTrap.checkSpeed();
    expect(speedTrap.ticketCount).toEqual(1);
  });
});
```

这将是使用存根的典型情况，我们可能只会在该测试中局部使用它。

## 模拟

在我们的例子中，模拟将是对象的更完整表示，它会覆盖依赖项的部分或全部行为。模拟可以，并且大多数时候会被我们套件中的多个测试重复使用。

它们有时也会用来断言给定的方法是按预期方式被调用的。

我们 Car 类的一个模拟版本示例如下：

```
class MockCar {
  startCallCount: number = 0;

  start() {
    this.startCallCount++;
  }
}
```

它可以用来编写另一个这样的测试：

```
describe("CarRemote", function() {
  it("starts the car when the start key is held", function() {
    var car = new MockCar();
    var remote = new CarRemote();
    remote.holdButton("start");
    expect(car.startCallCount).toEqual(1);
  });
});
```

模拟和存根之间最大的区别在于：

- 存根提供功能子集并带有“手动”行为覆盖，而
- 模拟通常设置期望并验证某些方法是否被调用

## HttpClient HttpTestingController

有了这些背景知识，让我们回到编写服务测试代码。

每次运行测试时都与实际 Spotify 服务交互是个糟糕的主意，但幸运的是，Angular 为我们提供了一种使用 HttpTestingController 创建假 HTTP 调用的方法。

这个类可以注入到 HttpClient 实例中，让我们控制 HTTP 交互的行为方式。我们可以以多种不同的方式进行干预和断言：我们可以手动设置响应，模拟 HTTP 错误，并添加期望，例如断言请求的 URL 是否符合我们的要求，提供的请求参数是否正确，等等。

这里的想法是，我们将为代码提供一个“假”的 HttpClient 库。这个“假”库在代码看来将是真正的 HttpClient 库：所有方法都匹配，它会返回响应等等。但是，我们实际上不会发出请求。

事实上，除了不发出请求之外，我们的 HttpTestingController 实际上还允许我们设置期望并监视我们期望的行为。

## TestBed.configureTestingModule 和 Providers

当我们测试 Angular 应用时，需要确保配置用于此测试的顶级 NgModule。这样做时，我们可以配置 providers、声明组件并导入其他模块：就像使用 NgModules 时一样。

有时在测试 Angular 代码时，我们会手动设置注入。这很好，因为它让我们对实际测试的内容有更多控制。

因此，在测试 HttpClient 请求时，我们不想注入“真实”的 HttpClient 类，而是想注入一个看起来像 HttpClient，但实际上会拦截请求并返回我们配置的响应的东西。

为了做到这一点，我们创建一个内部使用 HttpTestingController 的 HttpClient 类版本。

为了做到这一点，我们在 beforeEach 钩子中使用 TestBed.configureTestingModule。这个钩子接受一个回调函数，在每个测试运行前被调用，这为我们提供了配置替代类实现的绝佳机会。

```
code/routes/music/src/app/spotify.service.spec.ts
16 describe("SpotifyService", () => {
17   beforeEach(() => {
18     TestBed.configureTestingModule({
19       imports: [HttpClientTestingModule],
20       providers: [SpotifyService]
21     });
22   });
```

请注意，TestBed.configureTestingModule 接受 providers 键中的一个 providers 数组，供测试注入器使用。

## 测试 getTrack

现在，在为服务编写测试时，我们想验证我们是否调用了正确的 URL。

如果你有一段时间没有查看 Routing 章节中的音乐示例，可以在此处找到此示例的代码

