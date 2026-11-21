

- 2. 我们正在手动将其转换为 AddMessageAction

与其直接将这些对象作为对象创建，不如创建一个函数来创建这些对象。编写函数来创建操作的想法在 Redux 中非常常见，以至于该模式有了一个名称：操作创建者。

### 操作创建者

与其直接将 ADD_MESSAGE 操作作为对象创建，不如让我们创建一个函数来为我们做这件事：

```
class MessageActions {
  static addMessage(message: string): AddMessageAction {
    return {
      type: 'ADD_MESSAGE',
      message: message
    };
  }

  static deleteMessage(index: number): DeleteMessageAction {
    return {
      type: 'DELETE_MESSAGE',
      index: index
    };
  }
}
```

我们在这里创建了一个带有两个静态方法 addMessage 和 deleteMessage 的类。它们分别返回一个 AddMessageAction 和一个 DeleteMessageAction。

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_431_0.png)

你绝对不必为操作创建者使用静态方法。你可以使用普通函数、命名空间中的函数，甚至对象上的实例方法等。关键思想是以易于使用的方式组织它们。

现在让我们使用我们的新操作创建者：

```
code/redux/redux-chat/tutorial/08-action-creators.ts

let store = new Store<AppState>(reducer, { messages: [] });
console.log(store.getState()); // => { messages: [] }

store.dispatch(
  MessageActions.addMessage('Would you say the fringe was made of silk?'));
store.dispatch(
  MessageActions.addMessage("Wouldn't have no other kind but silk"));
store.dispatch(
  MessageActions.addMessage('Has it really got a team of snow white horses?'));

console.log(store.getState());

// =>
// messages:
// [ 'Would you say the fringe was made of silk?',
// "Wouldn't have no other kind but silk",
// 'Has it really got a team of snow white horses?' ]
```

这样感觉好多了！

一个额外的好处是，如果我们最终决定更改消息的格式，我们可以在不更新所有 dispatch 语句的情况下完成。例如，假设我们想要添加每条消息的创建时间。我们可以向 addMessage 添加一个 created_at 字段，现在所有 AddMessageActions 都将获得一个 created_at 字段：

```
class MessageActions {
  static addMessage(message: string): AddMessageAction {
    return {
      type: 'ADD_MESSAGE',
      message,
      // something like this
      created_at: new Date()
    };
  }
  // .....
```

## 使用真正的 Redux

> 如果您还没有，您将希望在 code/redux/redux-chat/tutorial 目录中运行 npm install。

我们需要做的第一件事是从 redux 包中导入 Action、Reducer 和 Store。我们还将顺便导入一个辅助方法 createStore：

```ts
// code/redux/redux-chat/tutorial/09-real-redux.ts
import {
  Action,
  Reducer,
  Store,
  createStore
} from 'redux';
```

接下来，与其在创建存储时指定初始状态，我们将让 reducer 创建初始状态。这里我们将此作为 reducer 的默认参数。这样，如果没有传入状态（例如，初始化时第一次调用），我们将使用初始状态：

```ts
// code/redux/redux-chat/tutorial/09-real-redux.ts
let initialState: AppState = { messages: [] };
let reducer: Reducer<AppState> =
  (state: AppState = initialState, action: Action) => {
```

这妙就妙在，我们的 reducer 的其余部分保持不变！

我们需要做的最后一件事是使用 Redux 的 createStore 辅助方法创建存储：

```
code/redux/redux-chat/tutorial/09-real-redux.ts

let store: Store<AppState> = createStore<AppState>(reducer);
```

之后，其他一切都能正常工作！

```
code/redux/redux-chat/tutorial/09-real-redux.ts

let store: Store<AppState> = createStore<AppState>(reducer);
console.log(store.getState()); // => { messages: [] }

store.dispatch(
  MessageActions.addMessage('Would you say the fringe was made of silk?'));
store.dispatch(
  MessageActions.addMessage('Wouldn't have no other kind but silk'));
store.dispatch(
  MessageActions.addMessage('Has it really got a team of snow white horses?'));
console.log(store.getState());
// ->
// { messages:
//   [ 'Would you say the fringe was made of silk?',
//     'Wouldn't have no other kind but silk',
//     'Has it really got a team of snow white horses?' ] }
```

既然我们已经掌握了在隔离状态下使用 Redux，下一步是将其与我们的 Web 应用程序连接起来。让我们现在就做。

## 在 Angular 中使用 Redux

在上一节中，我们介绍了 Redux 的核心，并展示了如何创建 reducer 并使用存储来在隔离状态下管理我们的数据。现在是时候升级一下，将 Redux 与我们的 Angular 组件集成了。

在本节中，我们将创建一个最小的 Angular 应用程序，其中仅包含一个可以通过按钮递增和递减的计数器。

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_435_0.png)

计数器应用

通过使用如此小的应用程序，我们可以专注于 Redux 和 Angular 之间的集成点，然后在下一节中进入更大的应用程序。但首先，让我们看看如何构建这个计数器应用程序！

> 在这里，我们将直接将 Redux 与 Angular 集成，中间不使用任何辅助库。有几个开源库的目标是使此过程更加容易，您可以在下面的参考部分中找到它们。
>
> 话虽如此，一旦您了解底层发生了什么（这正是我们在这里要讲解的内容），使用那些库就会容易得多。

### 规划我们的应用程序

如果您记得，规划我们的 Redux 应用程序的三个步骤是：

- 1. 定义我们中央应用程序状态的结构
- 2. 定义将更改该状态的操作，以及
- 3. 定义一个 reducer，它接收旧状态和一个操作，并返回一个新状态。

对于这个应用程序，我们只是要递增和递减一个计数器。我们在上一节中已经这样做过，因此我们的操作、存储和 reducer 都会非常熟悉。

编写 Angular 应用程序时还需要做的另一件事是决定在哪里创建组件。在这个应用程序中，我们将有一个顶级 AppComponent，它包含我们在屏幕截图中看到的视图。

从高层次来看，我们将执行以下操作：

- 1. 创建我们的存储，并通过依赖注入使其对整个应用程序可访问
- 2. 订阅存储的更改并在我们的组件中显示它们
- 3. 当发生变化（按下按钮）时，我们将向存储分发一个操作。

规划就够多了，让我们看看这在实践中是如何工作的！

### 设置 Redux

### 定义应用程序状态

让我们来看看我们的 AppState：

```
code/redux/redux-chat/redux-counter/src/app/app.state.ts
export interface AppState {
  counter: number;
};
```

在这里，我们将核心状态结构定义为 AppState - 它是一个具有一个键 counter 的对象，counter 是一个数字。在下一个示例（聊天应用程序）中，我们将讨论如何拥有更复杂的状态，但目前这已经足够了。

### 定义 Reducers

接下来，让我们定义 reducer，它将处理应用程序状态中计数器的递增和递减：

```
code/redux/redux-chat/redux-counter/src/app/counter.reducer.ts

```typescript
import {
  INCREMENT,
  DECREMENT
} from './counter.actions';

const initialState: AppState = { counter: 0 };

// Create our reducer that will handle changes to the state
export const counterReducer: Reducer<AppState> =
  (state: AppState = initialState, action: Action): AppState => {
    switch (action.type) {
      case INCREMENT:
        return Object.assign({}, state, { counter: state.counter + 1 });
      case DECREMENT:
        return Object.assign({}, state, { counter: state.counter - 1 });
      default:
        return state;
    }
  };
```
```

我们首先导入常量 `INCREMENT` 和 `DECREMENT`，它们由我们的操作创建者导出。它们只是定义为字符串 `'INCREMENT'` 和 `'DECREMENT'`，但如果我们拼写错误，编译器提供的额外帮助很好。我们稍后将查看那些操作创建者。

`initialState` 是一个 `AppState`，它将计数器设置为 0。

`counterReducer` 处理两个操作：`INCREMENT`，它将 1 加到当前计数器上，以及 `DECREMENT`，它减去 1。两个操作都使用 `Object.assign` 来确保我们不会 *变更* 旧状态，而是创建一个新对象并将其作为新状态返回。

既然我们在这里，让我们看看操作创建者

### 定义操作创建者

我们的操作创建者是返回定义要执行的操作的对象的函数。下面的 `increment` 和 `decrement` 返回一个定义适当类型的对象。

