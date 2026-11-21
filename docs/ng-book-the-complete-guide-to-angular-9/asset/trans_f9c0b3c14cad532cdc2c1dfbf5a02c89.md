

## 实现 UsersService

UsersService 的目的是为我们的应用程序提供一个了解当前用户的地方，并在当前用户发生变化时通知应用程序的其余部分。

我们需要做的第一件事是创建一个 TypeScript 类并添加 @Injectable 装饰器。

```
code:rxjs/rxjs-chat/src/app/user/users.service.ts

export class UsersService {
  // 'currentUser' contains the current user
  currentUser: Subject<User> = new BehaviorSubject<User>(null);

  public setCurrentUser(newUser: User): void {
    this.currentUser.next(newUser);
  }
}
```

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_345_0.png)

我们创建一个类，可以将其作为依赖项用于应用程序中的其他组件。简而言之，依赖注入的两个好处是：

- 我们让 Angular 处理对象的生命周期，并且
- 注入的组件更容易测试。

我们将在依赖注入一章中详细介绍 @Injectable，但结果是我们现在可以像这样将其他依赖项注入到构造函数中：

```
class UsersService {
  constructor(public someOtherService: SomeOtherService) {
    // do something with 'someOtherService' here
  }
}
```

### currentUser 流

接下来，我们设置一个用于管理当前用户的流：

```
code/rxjs/rxjs-chat/src/app/user/users.service.ts
12 currentUser: Subject<User> = new BehaviorSubject<User>(null);
```

这里有很多内容，让我们来拆解一下：

- 我们正在定义一个名为 currentUser 的实例变量，它是一个 Subject 流。
- 具体来说，currentUser 是一个 BehaviorSubject，将包含 User。
- 但是，此流的第一个值为 null（构造函数参数）。

如果你不太熟悉 RxJS，那么可能不知道 Subject 或 BehaviorSubject 是什么。你可以将 Subject 视为一个“读/写”流。

> 从技术上讲，Subject^81 同时继承自 Observable^82 和 Observer^83

流的一个后果是，由于消息会立即发布，新订阅者可能会错过流的最新值。BehaviorSubject 补偿了这一点。

BehaviorSubject^84 有一个特殊属性，即它存储最后一个值。这意味着流的任何订阅者都将接收最新值。这对我们来说非常好，因为这意味着应用程序的任何部分都可以订阅 UsersService.currentUser 流并立即知道当前用户是谁。

### 设置新用户

我们需要一种方法，在当前用户发生变化时（例如登录）将新用户发布到流中。

有两种方法可以为此公开 API：

- *81 https://github.com/Reactive-Extensions/RxJS/blob/master/doc/api/subjects/subject.md
- *82 https://github.com/Reactive-Extensions/RxJS/blob/master/doc/api/core/observable.md
- *83 https://github.com/Reactive-Extensions/RxJS/blob/master/doc/api/core/observer.md
- *84 https://github.com/Reactive-Extensions/RxJS/blob/master/doc/api/subjects/behaviorsubject.md

### 1. 直接将新用户添加到流中：

更新当前用户最直接的方法是让 UsersService 的客户端直接将新 User 发布到流中，如下所示：

```
UsersService.currentUser.subscribe((newUser) => {
  console.log('New User is: ', newUser.name);
})
```

```
// => New User is: originalUserName
```

```
let u = new User('Nate', 'anImgSrc');
UsersService.currentUser.next(u);
```

```
// => New User is: Nate
```

> 请注意，这里我们在 Subject 上使用 next 方法将新值推送到流中

这里的优点是我们可以重用流中的现有 API，因此我们没有引入任何新代码或 API

### 2. 创建 setCurrentUser(newUser: User) 方法

更新当前用户的另一种方法是在 UsersService 上创建一个帮助器方法，如下所示：

```
code/rxjs/rxjs-chat/src/app/user/users.service.ts
14 public setCurrentUser(newUser: User): void {
15   this.currentUser.next(newUser);
16 }
```

你会注意到我们仍然在 currentUser 流上使用 next 方法，那么为什么要费心这样做呢？

因为将 currentUser 的实现与流的实现解耦是有价值的。通过在 setCurrentUser 调用中封装 next

我们为自己留出了空间，可以更改 UsersService 的实现而不会破坏我们的客户端。

在这种情况下，我不会强烈推荐其中一种方法胜过另一种，但它可能对大型项目的可维护性产生重大影响。

> 第三种选择是让更新公开它们自己的流（即，我们放置更改当前用户操作的流）。我们将在下面的 MessagesService 中探讨此模式。

### UsersService.ts

把它们放在一起，我们的 UsersService 如下所示：

code/rxjs/rxjs-chat/src/app/user/users.service.ts

```
import { Injectable } from '@angular/core';
import { Subject, BehaviorSubject } from 'rxjs';
import { User } from './user.model';

/**
 * UserService manages our current user
 */
@Injectable()
export class UsersService {
  // 'currentUser' contains the current user
  currentUser: Subject<User> = new BehaviorSubject<User>(null);

  public setCurrentUser(newUser: User): void {
    this.currentUser.next(newUser);
  }
}

export const userServiceInjectables: Array<any> = [
  UsersService
];
```

## MessagesService

MessagesService 是此应用程序的支柱。在我们的应用中，所有消息都通过 MessagesService 流动。

与我们的 UsersService 相比，我们的 MessagesService 拥有更复杂的流。构成我们 MessagesService 的有五个流：3 个“数据管理”流和 2 个“操作”流。

三个数据管理流是：

- newMessages - 仅发布每个新消息一次
- messages - 发布当前消息的数组
- updates - 对消息执行操作

### newMessages 流

newMessages 是一个 Subject，将仅发布每个新消息一次。

```
code/rxjs/rxjs-chat/src/app/message/messages.service.ts

export class MessagesService {
  // a stream that publishes new messages only once
  newMessages: Subject<Message> = new Subject<Message>();
}
```

如果需要，我们可以定义一个帮助器方法将消息添加到此流中：

```
code/rxjs/rxjs-chat/src/app/message/messages.service.ts

addMessage(message: Message): void {
  this.newMessages.next(message);
}
```

另外，拥有一个流来获取某个线程中不来自特定用户的所有消息也很有帮助。例如，考虑 Echo Bot：

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_350_0.png)

真成熟，Echo Bot

在实现 Echo Bot 时，我们不希望进入无限循环并将机器人的消息重复发送给它自己。

要实现这一点，我们可以订阅 newMessages 流并过滤掉所有满足以下条件的消息：

- 属于此线程，并且
- 不是由机器人编写的。

你可以这样理解：对于给定的 Thread，我希望获得一个“属于”此 User 的消息流。

```
code/rxjs/rxjs-chat/src/app/message/messages.service.ts

94 messagesForThreadUser(thread: Thread, user: User): Observable<Message> {
95   return this.newMessages
96     .filter((message: Message) => {
97       // belongs to this thread
98       return message.thread.id === thread.id &&
99       // and isn't authored by this user
100       message.author.id !== user.id;
101   });
102 }
```

messagesForThreadUser 接受一个 Thread 和一个 User，并返回一个新的消息流，这些消息在该 Thread 上进行过滤且不是由该 User 编写的。也就是说，这是此 Thread 中“其他所有人”的消息流。

### messages 流

而 newMessages 发布单个消息，messages 流则发布最近消息的数组。

```
code/rxjs/rxjs-chat/src/app/message/messages.service.ts

19 messages: Observable<Message[]>;
```

> 类型 Message[] 与 Array<Message> 相同。编写相同内容的另一种方式是：Observable<Array<Message>>。当我们将 messages 的类型定义为 Observable<Message[]> 时，我们的意思是此流发布一个数组（消息数组），而不是单个消息。

那么 messages 如何填充呢？为此，我们需要讨论 updates 流和一种新模式：操作流。

### 操作流模式

其想法如下：

