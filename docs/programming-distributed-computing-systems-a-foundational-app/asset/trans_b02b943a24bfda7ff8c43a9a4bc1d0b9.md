

```
import "Std/List"

{- Utility function to check for list membership -}
def contains (#X l:(list X) x:X f:(/X X /Bool) : Bool =
    (not (null l) (filter l
        \y(X):Bool = (f x y))))

{- Utility function to remove element from list -}
def remove (#X l:(list X) x:X f:(/X X /Bool) : (List X) =
    (list.filter l \y(X):Bool = (not (f x y))))

def eqAgent (a1:Agent a2:Agent) : Bool =
    (val (rec aa1) = a1
    val (rec aa2) = a2
    (==$ (aa1.toString) (aa2.toString)))

def eqEvent (e1:Event e2:Event) : Bool =
    (val (rec ee1) = e1
    val (rec ee2) = e2
    (&& (==$ (ee1.getPublisher) (ee2.getPublisher))
    (==$ (ee1.getSpace) (ee2.getSpace))
    (==$ (ee1.getContent) (ee2.getContent))))
```

图 11.3 Pict 中用于列表操作以及 Agent 和 Event 相等性测试的实用函数。

最后两个——eqAgent 和 eqEvent——是用于检查 Agent 和 Event 相等性的实用函数。如果两个 Agent 具有相同的名称，则它们相等。请注意，由于 Agent 类型是递归的，我们需要显式地“展开”每个参数 Agent ai。我们使用 val (rec aa) = a 语法来获取记录（即 aa），从而可以访问 Agent ai 的操作（例如，toString）。如果两个 Event 具有相同的发布者和空间 Agent，并且内容相同，则它们相等。符号 (f => e1 e2 ... en e) 是折叠的语法糖，即 (f e1 (f e2 ... (f en e) ... ))。

## 11.3.2 Agent 行为

我们将 Agent 行为写在一个名为 agent.pi 的单独文件中。Agent 被定义为作用于共享封装状态的操作记录，内容如图 11.4 所示。

```
{-
- Agent implementation in Pict
-}

import "types"
import "event"

def agent (n:String) : Agent =
  (new name:^String
   run name!n
   new friends:^(List Agent)
   run friends!nil
   new wannaBe:^(List Agent)
   run wannaBe!nil
   new space:^(List Event)
   run space!nil

  {rec
  [
   toString = \res:!String = name?n = ( res!n | name!n )

   sendFriendReq = ...
   friendReq = ...
   removeFriend = ...

   publishMyEvent = ...
   publishEvent = ...
   sendEvent = ...

   printSpace = ...
  ]})
```

图 11.4 Pict 中的 Agent 实现。

状态被建模为携带状态变量的内部通道：名称通道携带 Agent 的名称，类型为 `String`；`friends` 和 `wannaBe` 通道各携带一个 Agent 列表；`space` 通道携带 Agent 空间中的事件列表。

Agent 定义导出的每个操作都使用类似的模式：通过相关通道读取信息来获取 Agent 的当前状态，执行特定于操作的动作（例如，通过响应通道发送数据或向控制台输出），并重新建立不变量，即保持内部通道填充了（可能已修改的）Agent 状态，以便能够满足后续请求。例如，`toString` 操作被实现为一个匿名抽象，它从相应的通道（`name?`）读取 Agent 的名称，并发送到响应通道（`res!`），同时通过将名称写回同一通道（`name!n`）来重新建立不变量。

图 11.5 定义了与友谊管理相关的 Agent 操作。

`sendFriendReq` 操作被实现为一个匿名抽象，它尝试与 Agent `a` 建立友谊。它还将对 Agent 自身的引用（`self`）作为第一个参数，以及用于发出操作完成信号的通道（`c`）作为最后一个参数。首先，它从相应的通道（`friends?`）读取当前的朋友列表。然后，它并发地重新建立不变量（`friends!f`），并检查 Agent `a` 是否已经是朋友。为此，它使用带有特定类型 `#Agent` 和相等函数 `eqAgent` 的通用 `contains` 实用函数。如果 Agent `a` 已经是朋友，则向控制台发送一条消息。否则，它需要将 Agent `a` 添加到尚未确认友谊的潜在朋友列表（`wannaBe`）中，并向 Agent `a` 发送友谊请求。要修改其状态，它首先读取当前的潜在朋友列表（`wannaBe?w`），然后通过向通道写入以 `a` 作为第一个元素的新列表（`wannaBe!(cons a w)`）来重新建立不变量。要向 Agent `a` 发送友谊请求，它使用展开的记录 `aa` 的 `friendReq` 操作。它将（折叠的）Agent `a` 作为第一个参数传递，该参数将在 `friendReq` 操作中占据 `self` 的位置，并将自身（`self`）作为第二个参数传递。请注意，`;` 语法用于接收完成信号并忽略它们。有关排序的更详细说明，请参见第 8.3.2 节。最后一步，通过通道 `c` 发送一个完成信号。

`friendReq` 操作表示来自 Agent `a` 的外部友谊请求。与前一个操作类似，它将对自身的引用（`self`）和用于发出操作完成信号的通道（`c`）作为其第一个和最后一个参数。首先，它读取当前的朋友列表并检查 Agent `a` 是否已经是朋友。如果是，它会在控制台打印一条相应的消息。否则，它会检查 `a` 是否在潜在朋友列表中（表示该 Agent 想要与 `a` 成为朋友），如果是，它会并发地执行三个操作：（1）它重新建立潜在朋友列表，从中移除 Agent `a`；（2）它将 `a` 添加到当前朋友列表中；（3）它向 `a` 发送友谊确认请求。将 Agent 从列表中移除

```
sendFriendReq = \[self:Agent a:Agent c:Sig] =
(val (rec aa) = a
friends?f = (friends!f |
if (contains #Agent f a eqAgent) then
((prNL (+$ "Already friends with: " (aa.toString))); ())
else
(((prNL "Sending friend request..."); ()) |
(wannaBe?w = (wannaBe!(cons a w) |
((aa.friendReq a self); ()) )
)
|
c![] )
```

```
friendReq = \[self:Agent a:Agent c:Sig] =
((prNL "Received a friend request..."); ()) |
(val (rec aa) = a
friends?f =
if (contains #Agent f a eqAgent) then
(friends!f |
((prNL (+$ "Already friends with: " (aa.toString))); ()))
else
wannaBe?w =
if (contains #Agent w a eqAgent) then
(wannaBe!(remove #Agent w a eqAgent) |
friends!(cons a f) |
((aa.friendReq a self); ()) )
else (friends!f | wannaBe!w)
)
c![] )
```

```
removeFriend = \[self:Agent a:Agent c:Sig] =
((prNL "Removing friend..."); ()) |
(val (rec aa) = a
friends?f =
if (not (contains #Agent f a eqAgent)) then
(friends!f |
((prNL (+$ "Not friends with: " (aa.toString))); ()))
else
((friends!(remove #Agent f a eqAgent) |
(aa.removeFriend a self); ()) )
)
c![] )
```

### Figure 11.5
Pict 中关于朋友关系的 Agent 操作。

潜在朋友列表的移除是通过使用通用 remove 实用函数来完成的。请注意，此实用函数会从列表中删除该朋友的所有出现项。友谊确认请求有助于确保 Agent a（ presumably 发起了友谊请求）也更新其朋友列表。如果 Agent a 既不在朋友列表中，也不在潜在朋友列表中，则单方面的友谊请求将被忽略，并且不变量将被重新建立（friends!f | wannaBe!w）。要形成友谊，由于它应该是对称的，两个 Agent 都必须通过使用 sendFriendReq 来发起相互交朋友的意图。

`removeFriend` 操作单方面将 Agent `a` 从朋友列表中移除。它还向 Agent `a` 发送请求，要求其从 `a` 的朋友列表中移除自身。

图 11.6 定义了与事件管理相关的 Agent 操作。

`publishMyEvent` 操作用于在 Agent 自己的空间中发布新事件。它接受对 Agent 自身的引用（self）、新事件的内容作为字符串（s）以及用于发出事件发布信号的通道（c）。首先，它使用第 11.3.3 节中描述的事件定义创建一个新事件。事件的发布者和空间 Agent 设置为该 Agent 本身。事件的内容从参数 s 传递。创建事件后，我们使用其 publish 操作请求其自行发布。请注意，我们将完成信号 c 传递给事件的发布操作，以将完成通知委托给该操作。

`publishEvent` 操作用于在另一个 Agent `a` 的空间中发布新事件。首先，我们检查 `a` 是否是朋友，只有在此时才会创建新事件并请求其自行发布。否则，我们会在控制台上打印一条消息，指出 `a` 不是朋友（因此，无法在其空间中发布），并通过通道 `c` 发送完成信号。

`sendEvent` 操作将事件 `e` 广播给 Agent 的所有朋友。它使用标准的通用高阶函数 `list.list.apply` 向 Agent 的朋友列表发送 `receiveEvent` 消息。创建的匿名抽象会展开每个朋友 Agent 的递归类型，并在获得的记录上使用 `receiveEvent` 来通知 Agent 关于事件 `e`。完成信号 `c` 会传递给 `list.apply` 以通知操作完成。

`receiveEvent` 操作负责将事件添加到 Agent 的空间中。由于我们将空间建模为一组事件，此操作首先检查事件是否已被添加，以防止重复。

最后，`printSpace` 操作用于打印 Agent 空间中的名称和所有事件。该操作读取名称和空间通道，通过将它们原样写回以保持 Agent 的不变量，然后继续打印 Agent 的名称及其空间中的事件。它使用带有匿名抽象的 `list.apply` 从递归封装中提取事件记录，并向每个事件发送打印消息。在此，我们使用函数式编程抽象来调用 `list.apply` 和 `;` 进行排序。有关更详细的说明，请参见第 8.3.2 节。

