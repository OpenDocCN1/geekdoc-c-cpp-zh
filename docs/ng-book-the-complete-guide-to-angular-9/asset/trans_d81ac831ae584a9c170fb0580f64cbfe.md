


```
// note: in a "real" app you should also exclude
// messages that were authored by the current user b/c they've
// already been "read"
if (m && m.isRead && !messagesInCurrentThread) {
    sum = sum + 1;
}
return sum;
});
});
}
}
```

如果你不是 TypeScript 专家，可能会觉得上面的语法有点难以解析。在 combineLatest 回调函数中，我们返回一个包含 currentThread 和 messages 作为其两个元素的数组。

然后我们订阅该流，并在函数调用中解构这些对象。接下来，我们对 messages 进行 reduce 操作，计算未读且不在当前线程中的消息数量。

## ChatNavBarComponent 模板

在我们的视图中，我们只剩下一件事要做：显示 unreadMessagesCount：

```
<nav class="navbar navbar-default">
  <div class="container-fluid">
    <div class="navbar-header">
      <a class="navbar-brand" href="https://ng-book.com/2">
        <img src="assets/images/logos/ng-book-2-minibook.png"/>
        ng-book
      </a>
    </div>
    <div class="navbar-text navbar-right">
      <button class="btn btn-primary" type="button">
        Messages <span class="badge">{{ unreadMessagesCount }}</span>
      </button>
    </div>
  </div>
</nav>
```

## 摘要

好了，如果把它们都放在一起，我们就拥有一个功能完整的聊天应用了！

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_403_0.png)

## 已完成的聊天应用

如果你查看 code/rxjs/rxjs-chat/src/app/data/chat-example-data.ts，你会看到我们为你编写了一些可以与之聊天的机器人。以下是 Reverse Bot 的代码摘录：

```
let rev: User = new User("Reverse Bot", require("images/avatars/female-avatar-4.png"));
let tRev: Thread = new Thread("Rev", rev.name, rev.avatarSrc);
```

```
code/rxjs/rxjs-chat/src/app/data/chat-example-data.ts

91   messagesService.messagesForThreadUser(tRev, rev)
92     .forEach((message: Message): void => {
93       messagesService.addMessage(
94         new Message({
95           author: rev,
96           text: message.text.split('').reverse().join(''),
97           thread: tRev
98         })
99     });
100   },
```

如上所示，我们通过使用 messagesForThreadUser 订阅了“Reverse Bot”的消息。尝试编写几个自己的机器人。

## TypeScript 中的 Redux 简介

在本章和下一章中，我们将探讨一种名为 Redux 的数据架构模式。在本章中，我们将讨论 Redux 背后的理念，构建我们自己的微型版本，然后将其与 Angular 集成。在下一章中，我们将使用 Redux 构建一个更大的应用程序。

到目前为止，在我们的大多数项目中，我们以相当直接的方式管理状态：我们倾向于从服务中获取数据并在组件中渲染它们，沿着组件树传递值。

以这种方式管理我们的应用程序对于较小的应用程序来说没问题，但随着应用程序的增长，让多个组件管理状态的不同部分变得麻烦。例如，将所有值都传递下我们的组件树存在以下缺点：

- **中间属性传递** - 为了将状态传递给任何组件，我们必须通过 `inputs` 将值向下传递。这意味着有许多中间组件在传递它们并不直接使用或关心的状态
- **重构不灵活** - 因为我们通过组件树传递 `inputs`，所以在父组件和子组件之间引入了一种通常不必要的耦合。这使得将子组件放到层级结构中的其他位置变得更加困难，因为我们必须更改所有新的父组件来传递状态
- **状态树与 DOM 树不匹配** - 我们的状态的“形状”通常与视图/组件层级的“形状”不匹配。通过 `props` 将所有数据传递组件树时，当我们需要引用树中远处分支的数据时会遇到困难
- **贯穿整个应用的状态** - 如果我们通过组件管理状态，就很难获取应用程序总状态的快照。这使得难以知道哪个组件“拥有”特定的数据片段，以及哪些组件关心更改

将数据从组件中提取到服务中非常有帮助。至少如果服务是我们数据的“所有者”，我们就更清楚该把东西放在哪里。但这引出了一个新问题：对于“服务拥有”的数据，最佳实践是什么？我们可以遵循任何模式吗？事实上，是有的。

在本章中，我们将讨论一种名为 Redux 的数据架构模式，它旨在帮助解决这些问题。我们将实现自己的 Redux 版本，它将把 **我们的所有状态存储在一个地方**。将应用程序的 **所有** 状态都保存在一个地方的想法可能听起来有点疯狂，但结果却出奇地令人愉快。

## Redux

如果你还没有听说过 Redux，可以在官方网站上了解一些相关信息。Web 应用程序数据架构正在发展，传统的数据结构方式对于大型 Web 应用程序来说已不太足够。Redux 非常流行，因为它既强大又易于理解。

数据架构可能是一个复杂的话题，因此 Redux 最好的特性可能是它的简单性。如果将 Redux 剥离到其核心，Redux 的代码少于 100 行。

我们可以使用 Redux 作为应用程序的骨干来构建功能丰富、易于理解的 Web 应用程序。但首先，让我们一步步了解如何编写一个最小的 Redux，稍后我们将在更大的应用程序中实践这些理念时总结出涌现的模式。

- http://redux.js.org/

有几次尝试使用 Redux 或创建与 Angular 配合使用的 Redux 灵感系统。两个值得注意的示例是：

- ngrx/store
- angular2-redux

ngrx 是一种深受 Redux 启发、高度基于 Observable 的架构。angular2-redux 将 Redux 本身作为依赖项，并添加了一些 Angular 辅助功能（依赖注入、Observable 包装器）。

在这里，我们两者都不会使用。相反，我们将直接使用 Redux 来展示概念，而不引入新的依赖。话虽如此，这两个库在编写应用程序时可能对你有所帮助。

## Redux：关键理念

Redux 的关键理念如下：

- 应用程序的所有数据都在一个名为 state 的单一数据结构中，该结构保存在 store 中
- 你的应用程序从这个 store 中读取 state
- 这个 store 永远不会被直接修改
- 用户交互（以及其他代码）触发描述发生了什么的 actions
- 一个新的 state 由一个名为 reducer 的函数将旧 state 和 action 组合而成

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_408_0.png)

Redux 核心

如果上面的项目列表还不清楚，不用担心——将这些理念付诸实践是本章其余部分的目标。

## Redux 核心理念

## 什么是 reducer？

首先让我们谈谈 reducer。reducer 的想法是：它接收旧 state 和一个 action，并返回一个新 state。

reducer 必须是一个纯函数 [¹⁰⁰](https://en.wikipedia.org/wiki/Pure_function)。也就是说：

1. 它不得直接修改当前 state
2. 它不得使用参数之外的任何数据

换句话说，纯函数在给定相同参数集时始终返回相同的值。并且纯函数不会调用任何对外部世界产生影响的函数，例如：没有数据库调用，没有 HTTP 调用，也没有修改外部数据结构。

Reducer 应始终将当前 state 视为只读。Reducer 不会更改 state，而是返回一个新 state。（通常这个新 state 会从旧 state 的副本开始，但我们先不急于求成。）

让我们定义我们的第一个 reducer。请记住，这里涉及三个要素：

1. Action，定义要做什么（带可选参数）
2. state，存储我们应用程序中所有的数据
3. Reducer，接收 state 和 action 并返回一个新 state。

## 定义 Action 和 Reducer 接口

由于我们使用 TypeScript，我们希望确保整个过程都是类型化的，因此让我们为 Action 和 Reducer 设置接口：

### Action 接口

我们的 Action 接口如下：

```
code/redux/redux-chat/tutorial/01-identity-reducer.ts
interface Action {
  type: string;
  payload?: any;
}
```

请注意，我们的 Action 有两个字段：

1. type 和
2. payload

type 将是一个描述操作的标识字符串，例如 INCREMENT 或 ADD_USER。payload 可以是任何类型的对象。payload? 上的 ? 表示该字段是可选的。

### Reducer 接口

我们的 Reducer 接口如下：

