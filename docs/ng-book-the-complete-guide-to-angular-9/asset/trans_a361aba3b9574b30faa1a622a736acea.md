
<p>
<button (click)="increment()"
class="btn btn-primary">
增加
</button>
<button (click)="decrement()"
class="btn btn-default">
减少
</button>
</p>
</div>
</div>
</div>
</div>

这里需要注意三点，我们正在：

- 1. 在 {{ counter }} 中显示计数器的值
- 2. 在按钮中调用 increment() 函数，以及
- 3. 在按钮中调用 decrement() 函数。

## 构造函数

请记住，此组件依赖于 Store，因此我们需要在构造函数中注入它。这是我们使用自定义 AppStore 令牌来注入依赖项的方法：

```
code/redux/redux-chat/redux-counter/src/app/app.component.ts
import { Component, Inject } from '@angular/core';
import { Store } from 'redux';
import { AppStore } from './app.store';
import * as AppState from './app.state';
import { CounterActions } from './counter.actions';

@Component({
selector: 'app-root',
templateUrl: './app.component.html',
styleUrls: ['./app.component.css']
})
export class AppComponent {
  counter: number;

  constructor(@Inject(AppStore) private store: Store<AppState>) {
    store.subscribe(() => this.readState());
    this.readState();
  }

  readState() {
    const state: AppState = this.store.getState() as AppState;
    this.counter = state.counter;
  }

  increment() {
    this.store.dispatch(CounterActions.increment());
  }

  decrement() {
    this.store.dispatch(CounterActions.decrement());
  }
}
```

我们使用 @Inject 装饰器来注入 AppStore - 请注意，我们将变量 store 的类型定义为 Store<AppState>。使用与所注入依赖项类型不同的注入令牌，与使用类作为注入令牌（Angular 会推断要注入的内容）略有不同。

我们将 store 设置为实例变量（使用 private store）。现在我们有了 store，可以监听更改。在这里，我们调用 store.subscribe 并调用 this.readState()，我们将在下面定义它。

store 仅在派发新操作时才会调用 subscribe，因此在此情况下，我们需要确保至少手动调用一次 readState，以确保我们的组件获取初始数据。

readState 方法从我们的 store 中读取并将 this.counter 更新为当前值。因为 this.counter 是此类上的属性并在视图中绑定，Angular 会检测到其变化并重新渲染此组件。

我们定义了两个辅助方法：increment 和 decrement，它们各自将相应的操作派发到 store。

## 把所有内容整合在一起

## 试一试！

```
cd code/redux/redux-chat/redux-counter
npm install
npm start
open http://localhost:4200
```

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_447_0.png)

计数器应用示例

恭喜！你已创建第一个 Angular 和 Redux 应用！

## 接下来

既然我们已使用 Redux 和 Angular 构建了一个基本应用，我们应该尝试构建一个更复杂的应用。在构建更大的应用时，我们会遇到新的挑战，例如：

- 我们如何合并 reducers？
- 我们如何从 state 的不同分支中提取数据？
- 我们应该如何组织 Redux 代码？

在下一章中，我们将构建一个聊天应用，解决所有这些问题！

## 参考资料

如果您想了解更多关于 Redux 的信息，以下是一些优秀资源：

- 官方 Redux 网站^116
- Redux 创建者的此视频教程^117
- 实战 Redux^118（演示文稿幻灯片）
- 高阶 reducer 的威力^119

要了解更多关于 Redux 和 Angular 的信息，请查看：

- angular2-redux^120
- ng2-redux^121
- ngrx/store^122

116 http://redux.js.org/
117 https://egghead.io/courses/getting-started-with-redux
118 https://speakerdeck.com/christian/real-world-redux
119 http://slides.com/omnidan/hor
120 https://github.com/InfomediaLtd/angular2-redux
121 https://github.com/angular-redux/ng2-redux
122 https://github.com/ngrx/store

## Angular 中的中级 Redux

在上一章中，我们学习了 Redux，这是一种流行且优雅的数据架构。在该章中，我们构建了一个极其基本的应用，将我们的 Angular 组件和 Redux store 连接在一起。

在本章中，我们将采纳这些思想并在其基础上构建，以创建一个更复杂的聊天应用。

以下是我们将要构建的应用的截图：

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_449_0.png)

已完成的聊天应用

## 本章背景

在本书前面，我们使用 RxJS 构建了一个聊天应用。我们将再次构建同一个应用，只不过这次使用 Redux。其目的是让您能够比较和对比同一应用在不同数据架构策略下的工作方式。

您不需要阅读过 RxJS 章节就能学习本章。本章与 RxJS 章节相对独立。如果您读过那一章，您可以浏览本节中代码大体相同的部分（例如，数据模型本身变化不大）。

我们确实期望您已阅读过上一章 Redux 章节，或至少对 Redux 有一定了解。

## 聊天应用概览

在此应用中，我们提供了几个您可以聊天的机器人。打开代码并试一试：

```
cd code/redux/redux-chat
npm install
npm start
```

现在在浏览器中打开 http://localhost:4200。

请注意此应用的几点：

- 您可以点击线程与其他人聊天
- 机器人会根据其个性向您回复消息
- 右上角的未读消息计数与未读消息数量保持同步

让我们看看此应用的构建概览。我们有

- 3 个顶级 Angular 组件
- 3 个模型
- 以及 2 个 reducers，及其各自的操作创建器

让我们逐一查看它们。

## 组件

页面分解为三个顶级组件：

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_451_0.png)

Redux 聊天顶级组件

- ChatNavBarComponent - 包含未读消息计数
- ChatThreadsComponent - 显示可点击的线程列表，以及最近的消息和对话头像
- ChatWindowComponent - 显示当前线程中的消息，并带有一个用于发送新消息的输入框

## 模型

此应用还有三个模型：

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_452_0.png)

Redux 聊天模型

- User - 存储聊天参与者的信息
- Message - 存储单个消息
- Thread - 存储消息集合以及关于对话的一些数据

## Reducers

在此应用中，我们有两个 reducers：

- UsersReducer - 处理当前用户的信息
- ThreadsReducer - 处理线程及其消息

## 摘要

从高层次来看，我们的数据架构如下：

- 关于用户和线程（包含消息）的所有信息都包含在我们的中央 store 中
- 组件订阅该 store 的更改并显示相应数据（未读计数、线程列表、消息本身）
- 当用户发送消息时，我们的组件会向 store 派发一个操作

在本章剩余部分，我们将深入探讨如何使用 Angular 和 Redux 实现此功能。我们将先实现我们的模型，然后了解如何创建我们的 app state 和 reducers，最后实现组件。

## 实现模型

让我们先从简单的内容开始，看看模型。

我们将把每个模型定义指定为接口。这不是强制性的，如果您愿意，可以自由使用更复杂的对象。话虽如此，具有会改变其内部状态的方法的对象可能会破坏我们所追求的函数式模型。

也就是说，对我们 app state 的所有更改都应仅由 reducers 进行 - state 中的对象本身应是不可变的。

因此，通过为我们的模型定义接口，

- 1. 我们能够确保我们正在使用的对象在编译时符合预期格式，并且
- 2. 我们不会冒有人意外向模型对象添加会以意外方式工作的方法的风险。

### User

我们的 User 接口具有 id、name 和 avatarSrc。

```typescript
/**
 * A User represents an agent that sends messages
 */
export interface User {
  id: string;
  name: string;
  avatarSrc: string;
  isClient?: boolean;
}
```

我们还有一个布尔值 isClient（问号表示该字段是可选的）。对于代表客户端（即使用该应用的人）的 User，我们将此值设置为 true。
