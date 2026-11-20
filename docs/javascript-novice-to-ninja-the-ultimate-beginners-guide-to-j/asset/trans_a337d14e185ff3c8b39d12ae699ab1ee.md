

作为参数的 n 的新值和新序列。新序列通过将旧序列和 n 的值放入一个新数组中，并对旧序列应用展开运算符来构建。

让我们看看数字 18 会发生什么：

```
collatz(18);
<< 'Sequence took 21 steps. It was
~> 18,9,28,14,7,22,11,34,17,52,26,13,40,20,10,5,16,8,4,2,1'
```

如你所见，它用了 21 步，但最终以 1 结束。

试着使用这个函数，看看你能否找到一个大于 5 x 2^nth 且不以 1 结尾的值——如果你做到了，你就会出名！

## 回调

我们在第 4 章中介绍了回调。你会记得，它们是作为参数传递给其他函数，然后在被传递到的函数内部被调用的函数。

## 事件驱动的异步编程

回调可用于促进事件驱动的异步编程。JavaScript 是一个单线程环境，这意味着同一时间只会处理一段代码。这看起来可能是一种限制，但可以使用非阻塞技术来确保程序继续运行。与其等待事件发生，不如创建一个在事件发生时被调用的回调。这意味着代码可以按无序方式运行，或者异步运行。事件可以是 DOM 事件，例如我们在第 7 章中查看的 click 和 keyPress，但也可以是文件下载完成、数据库返回的数据或复杂操作的结果等事件。通过使用回调，我们确保等待这些任务完成不会阻塞程序其他部分的执行。任务完成后，回调将在返回到程序其余部分之前被调用。

下面是一个名为 `wait()` 的函数示例，它接受一个回调。为了模拟需要一段时间才能完成的操作，我们可以使用 `setTimeout()` 函数在给定秒数后调用回调：

```
function wait(message, callback, seconds){
setTimeout(callback,seconds * 1000);
console.log(message);
}
```

现在让我们创建一个要使用的回调函数：

```
function selfDestruct(){
console.log('BOOOOM!');
}
```

如果我们调用 `wait()` 函数然后向控制台记录一条消息，我们可以看到 JavaScript 是如何异步工作的：

```
wait('This tape will self-destruct in five seconds ... ',
⇒ selfDestruct, 5);
console.log('Hmmm, should I accept this mission or not ...
⇒ ?');
<< 'This tape will self-destruct in five seconds ... '
<< 'Hmmm, should I accept this mission or not ... ?'
<< 'BOOOOM!'
```

当调用 `wait()` 函数时，其中的任何代码都会运行，因此会显示消息“This tape will self-destruct in five seconds ... ”。`setTimeout()` 函数是异步的，这意味着作为参数提供的回调会被放在栈顶，一旦程序的其余部分运行完毕，该栈就会被清除。这意味着控制权被交还给程序，程序的下一行代码会运行，显示消息“Hmmm, should I accept this mission or not ... ?”。然后，五秒后，从栈中取出回调并调用它。这表明 `setTimeout()` 函数没有阻塞程序的其余部分运行。这被称为 JavaScript 事件循环。

不过，请记住，JavaScript 仍然是单线程的，因此同一时间只能发生一个任务。如果一个事件只需要很短的时间才能发生，它仍然必须等到程序的其他部分执行完毕后才会调用回调。例如，让我们看看如果将等待时间设置为零秒会发生什么：

```
wait('This tape will self-destruct immediately ... ', 
↳ selfDestruct, 0);
console.log("Hmmm, should I accept this mission or not ...
↳ ?");
<< 'This tape will self-destruct immediately ... '
<< "Hmmm, should I accept this mission or not ... ?"
<< 'BOOOOM!'
```

请注意，尽管等待时间设置为零秒，wait() 函数中的回调仍然最后被调用。我们原本期望回调能立即被调用，但回调总是必须等待当前执行栈完成后才会被调用。在这种情况下，当前执行栈是函数的其余部分以及控制台中已输入的代码。这些代码执行完毕后，回调会在将控制权交还给主程序之前被调用。

## 回调地狱

JavaScript 中异步编程使用量的增加意味着越来越多的回调被使用。这可能会导致混乱且令人困惑的“意大利面条代码”。这是指在同一个函数中使用多个回调，导致大量难以理解的嵌套块。

回调地狱是用来指代这团乱麻代码的术语。为了说明这一点，假设我们编写了一个需要完成以下任务的游戏：

- 用户登录并返回用户对象
- 然后使用用户 ID 从服务器获取玩家信息
- 然后根据玩家信息加载游戏

所有这些操作都是异步的，因此可以编写为使用回调的函数，每个任务完成后调用回调。

代码可能如下面的片段所示：

```
login(userName, function(error, user) {
    if(error) {
        throw error;
    } else {
        getPlayerInfo(user.id, function(error,info){
            if(error){
                throw error;
            } else {
                loadGame(info, function(error,game) {
                    if(error){
                        throw error;
                    } else {
                        // code to run game
                    }
                });
            }
        });
    }
});
```

你可能已经注意到，上面的示例中并没有多少实际代码。该示例仅显示从一个函数到另一个函数的流程，但由于大量嵌套的 if-else 语句，它仍然显得极其复杂。实际上，为了实现 login()、getPlayerInfo() 和 loadGame() 函数的实际功能，会有更多代码。

### 错误优先回调

上面的代码示例使用了由 Node.js 推广的错误优先回调风格。在这种编程模式中，回调有两个参数。第一个是错误参数，如果在完成操作时出错，则提供一个错误对象。第二个参数是操作返回的任何数据，可以在回调体中使用。

### Promise

一个 **Promise** 表示异步操作的未来结果。Promise 并没有做回调无法实现的事情，但它们有助于简化过程，并避免使用多个回调可能导致的晦涩代码。

### Promise 生命周期

创建 Promise 时，它会调用一个异步操作，并被认为处于 _挂起_ 状态。在操作进行期间，它保持在此状态。在这个阶段，Promise 被认为是 _未解决_。一旦操作完成，Promise 被认为已 _已解决_。已 settled 的 Promise 可能会产生两种不同的结果：

- 已解决 — 异步操作已成功完成。
- 已拒绝 — 异步操作未按预期工作、未成功完成或导致错误。

这两种结果都会返回任何相关数据，你可以根据 Promise 的结果采取适当的操作。

### 超级 Promise

想象一下，如果一个可疑的角色给你一颗红色药丸，并承诺如果你服用它，你就会成为超级英雄。作为一个爱冒险的人，你吞下药丸并等待看看会发生什么。你目前处于 Promise 的 pending 阶段，等待看看结果会是什么。

突然，你发现自己拥有子弹时间般的躲避子弹的能力！Promise 已经 resolved，现在你需要去使用你新获得的能力。

但如果什么都没发生，你会拒绝这个 Promise，并警告人们有个陌生人在四处分发红色药丸并编造荒诞的故事。

这个场景为 Promise 的各个阶段增添了漫画书般的色彩。在等待操作结果（服用药丸）时，存在 pending 阶段。然后，一旦 Promise 已 settled，你就会以适当的方式处理结果——如果 Promise 已 resolved，则使用你的超能力；如果没有成功，则处理任何问题。

《汉堡派对的 Promise³》是 Mariko Kosaka 的一篇精彩文章，它通过将 Promise 与点汉堡进行比较来解释 Promise 的概念！

### 创建 Promise

使用构造函数创建 Promise。它接受一个名为执行器的函数作为参数。执行器初始化 Promise 并启动异步操作。它还接受两个函数作为参数：如果操作成功，则调用 resolve() 函数；如果操作失败，则调用 reject() 函数。Promise 的一般布局如下面的代码所示：

```
const promise = new Promise((resolve, reject) => {
  // initialization code goes here
  if (success) {
    resolve(value);
  } else {
    reject(error);
  }
});
```

