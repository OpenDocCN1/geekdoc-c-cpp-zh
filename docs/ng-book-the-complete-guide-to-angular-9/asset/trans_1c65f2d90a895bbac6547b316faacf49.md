
Our UsersReducer 接受 UsersState 作为第一个参数。请注意，这不是 AppState！我们的“子 reducer”仅处理状态树的其分支。

与所有 reducer 一样，Our UsersReducer 返回一个新状态，在此情况下它是 UsersState 类型。

接下来，我们根据 action.type 进行分支处理，并处理 UserActions.SET_CURRENT_USER。

为了设置当前用户，我们需要从传入的 action 中获取用户。为此，我们首先将 action 转换为 UserActions.SetCurrentUserAction，然后读取 user 字段。

> 最初创建 SetCurrentUserAction 而后又根据类型字符串而非直接使用类型进行分支处理，这看起来可能有点奇怪。
>
> 确实，我们在这里有点在与 TypeScript 作对。当 TypeScript 编译为 JavaScript 时，我们会丢失接口元数据。我们可以尝试某种形式的反射（通过装饰器元数据，或查看构造函数等）。
>
> 虽然在 dispatch 时将 SetCurrentUserAction 向下转换为 Action 然后再转换回来有点丑陋，但这是为该应用处理这种“多态分发”的一种直接且可移植的方式。

我们需要返回一个新的 UsersState。由于 UsersState 只有一个键，我们返回一个对象，将 currentUser 设置为传入 action 的 user。

## 线程和消息概述

我们应用程序的核心是线程中的消息。我们需要支持三个操作：

- 1. 向状态中添加新线程
- 2. 向线程添加消息
- 3. 选择线程

让我们先创建一个新线程

## 添加新线程的动作创建者

这是向我们的状态中添加新 Thread 的动作创建者：

```
code/redux/redux-chat/src/app/thread/thread.actions.ts
22 export const ADD_THREAD = '[Thread] Add';
23 export interface AddThreadAction extends Action {
24   thread: Thread;
25 }
26 export const addThread: ActionCreator<AddThreadAction> =
27   (thread) => ({
28     type: ADD_THREAD,
29     thread: thread
30   });
```

请注意，这在结构上与我们之前的动作创建者非常相似。我们定义了一个可用于分支处理的 const `ADD_THREAD`、一个自定义的 `Action`，以及一个生成 Action 的动作创建者 `addThread`。

请注意，我们在这里并不初始化 `Thread` 本身——`Thread` 是作为参数接受的。

## 添加新线程的 Reducer

现在让我们通过处理 `ADD_THREAD` 来启动我们的 ThreadsReducer：

```
code/redux/redux-chat/src/app/thread/threads.reducer.ts
45 export const ThreadsReducer =
46   function(state: ThreadsState = initialState, action: Action): ThreadsState {
47   switch (action.type) {
48   // Adds a new Thread to the list of entities
49   case ThreadActions.ADD_THREAD: {
50     const thread = (<ThreadActions.AddThreadAction>action).thread;
51     if (state.ids.includes(thread.id)) {
52       return state;
53     }
54     return {
ids: [ ...state.ids, thread.id ],
currentThreadId: state.currentThreadId,
entities: Object.assign({}, state.entities, {
  [thread.id]: thread
});
};
}
// Adds a new Message to a particular Thread
```

我们的 ThreadsReducer 处理 ThreadsState。当处理 ADD_THREAD 动作时，我们将动作对象转换回 ThreadActions.AddThreadAction，然后提取出 Thread。

接下来，我们检查这个新的 thread.id 是否已经出现在 state.ids 列表中。如果是，则不做任何更改，而是返回当前状态。

但是，如果这个线程是新的，那么我们需要将其添加到当前状态中。

请记住，在创建新的 ThreadsState 时，我们需要小心不要修改旧状态。这看起来比我们迄今为止处理的任何状态都要复杂，但原则上差别不大。

我们首先将 thread.id 添加到 ids 数组中。这里我们使用 ES6 展开运算符 (...) 来表示我们要将现有的 state.ids 全部放入这个新数组，然后将 thread.id 追加到末尾。

当我们添加新线程时，currentThreadId 不会改变，因此对于此字段，我们返回旧的 state.currentThreadId。

对于 entities，请记住它是一个对象，其中键是每个线程的字符串 id，值是线程本身。我们在这里使用 Object.assign 来创建一个新对象，将旧的 state.entities 与我们新添加的线程合并为一个新对象。

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_465_0.png)

当我们需要进行更改时，你可能有点厌倦了仔细复制这些对象。这是一种常见的反应！事实上，在这里不小心造成突变很容易。

这就是 Immutable.js 被编写的原因。Immutable.js 经常与 Redux 一起用于此目的。当我们使用 Immutable 时，这些仔细的更新会为我们处理。

我建议你看看 Immutable.js，看看它是否适合你的 reducers。

现在我们可以向中央状态添加新线程了！

## 添加新消息的动作创建者

既然我们有了线程，就可以开始向其中添加消息了。

让我们定义一个用于添加消息的新动作：

```
code/redux/redux-chat/src/app/thread/thread.actions.ts

export const ADD_MESSAGE = '[Thread] Add Message';
export interface AddMessageAction extends Action {
  thread: Thread;
  message: Message;
}
```

AddMessageAction 将一个 Message 添加到 Thread 中。

这是添加消息的动作创建者：

```
code/redux/redux-chat/src/app/thread/thread.actions.ts

export const addMessage: ActionCreator<AddMessageAction> =
  (thread: Thread, messageArgs: Message): AddMessageAction => {
    const defaults = {
      id: uuid(),
      sentAt: new Date(),
      isRead: false,
      thread
    };

    const message: Message = Object.assign({}, defaults, messageArgs);

    return {
      type: ADD_MESSAGE,
      thread,
      message: message
    };
  };
```

addMessage 动作创建者接受一个 thread 和一个用于构建消息的对象。请注意，我们在这里保留了一组默认值。其理念是，我们希望封装创建 id、设置时间戳和设置 isRead 状态。例如，想要发送消息的人不应该担心 UUID 是如何生成的。

话虽如此，使用此库的客户端可能事先构建了消息，如果他们发送带有现有 id 的消息，我们希望保留它。为了启用这种默认行为，我们将 messageArgs 合并到 defaults 中，并将这些值复制到一个新对象。

最后，我们返回带有 thread 和新 message 的 ADD_MESSAGE 动作。

## 添加新消息的 Reducer

现在我们将 ADD_MESSAGE 处理程序添加到我们的 ThreadsReducer 中。当添加新消息时，我们需要获取 thread 并将消息添加到其中。

这里有一个需要处理的棘手问题，目前可能不太明显：如果 thread 是“当前线程”，我们需要将此消息标记为已读。

用户始终会有一个他们正在查看的“当前线程”。我们将规定，如果向当前线程添加新消息，则它会自动标记为已读。

```
code/redux/redux-chat/src/app/thread/threads.reducer.ts

case ThreadActions.ADD_MESSAGE: {
    const thread = (<ThreadActions.AddMessageAction>action).thread;
    const message = (<ThreadActions.AddMessageAction>action).message;

    // special case: if the message being added is in the current thread, then
    // mark it as read
    const isRead = message.thread.id === state.currentThreadId ?
        true : message.isRead;

    const newMessage = Object.assign({}, message, { isRead: isRead });

    // grab the old thread from entities
    const oldThread = state.entities[thread.id];

    // create a new thread which has our newMessage
    const newThread = Object.assign({}, oldThread, {
        messages: [...oldThread.messages, newMessage]
    });

    return {
        ids: state.ids, // unchanged
        currentThreadId: state.currentThreadId, // unchanged
        entities: Object.assign({}, state.entities, {
            [thread.id]: newThread
        })
    };
}
// Select a particular thread in the UI
```

代码有点长，因为我们小心不要修改原始 thread，但原则上与我们迄今所做的没有太大区别。

我们首先提取 thread 和 message。

接下来，如果消息属于“当前线程”，我们将其标记为已读（我们将在下一节中查看如何设置当前线程）。
