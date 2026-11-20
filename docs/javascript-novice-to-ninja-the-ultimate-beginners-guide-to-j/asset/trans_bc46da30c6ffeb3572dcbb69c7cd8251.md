

## 一个骰子示例

让我们看一个使用第5章创建的dice对象的promise示例：

```javascript
const dice = {
    sides: 6,
    roll() {
    return Math.floor(this.sides * Math.random()) + 1;
    }
}
```

现在让我们创建一个promise，它使用dice.roll()方法作为异步操作，并将掷出1视为失败，任何其他数字视为成功：

```javascript
const promise = new Promise((resolve, reject) => {
    const n = dice.roll();
    setTimeout(() => {
    (n > 1) ? resolve(n) : reject(n);
    }, n * 1000);
});
```

这会创建一个名为promise的变量，保存对promise的引用。promise调用roll()方法并将返回值存储在名为n的变量中。接下来，我们使用if-else块来指定成功（掷出大于1的任何数字）和失败（掷出1）的条件。我们在第9章中遇到的setTimeout()方法用于根据掷出的数字添加短暂延迟。这是为了模拟异步操作完成所需的时间。

请注意，resolve()和reject()函数都返回n变量的值。这在处理promise完成后的结果时很有用。

## 处理已完成的 Promise

一旦promise已完成，就可以使用`then()`方法来处理结果。该方法接受两个参数。第一个是_完成函数_，在promise被resolve时调用。从`resolve()`函数返回的任何数据都会传递给这个函数。第二个参数是拒绝函数，如果promise被reject则调用。与完成函数类似，拒绝函数接收从`reject()`函数返回的任何数据。

在我们的骰子示例中，两个函数都将接收掷出的数字的值。让我们看看如何处理它：

```javascript
promise.then(
  result => console.log(`Yes! I rolled a ${result}`),
  result => console.log(`Drat! ... I rolled a ${result}`)
);
```

第一个参数只是一个函数，它向控制台记录一条庆祝消息，说明掷出的数字（这作为变量`result`传递给`then()`方法）。第二个参数记录一条恼怒的消息，并再次说明掷出的数字。

或者，可以使用`catch()`方法来指定操作失败时该做什么：

```javascript
promise.catch(result => console.log(`Drat! ... I rolled a ${result}`));
```

`then()`和`catch()`方法可以链式调用，以形成对如何处理promise结果的简洁描述：

```javascript
promise.then(result => console.log(`I rolled a ${result}`))
  .catch(result => console.log(`Drat! ... I rolled a ${result}`));
```

要尝试这段代码，请将以下代码粘贴到浏览器控制台中，或在启用ES6/Babel的JS Bin中使用⁴：

```javascript
const dice = {
    sides: 6,
    roll() {
    return Math.floor(this.sides * Math.random()) + 1;
    }
};

console.log('Before the roll');

const roll = new Promise((resolve, reject) => {
    const n = dice.roll();
    if (n > 1) {
    setTimeout(() => resolve(n), n * 200);
    } else {
    setTimeout(() => reject(n), n * 200);
    }
});

roll.then(result => console.log(`I rolled a ${result}`))
  .catch(result => console.log(`Drat! ... I rolled a ${result}`));

console.log('After the roll');
```

当你按下“Run”按钮时，应该在控制台中看到以下输出：

```
before promise
promise pending...
after promise
```

然后应该会有一个暂停，在promise被resolve之后，跟随结果消息：

```
Drat! ... I rolled a 1
```

控制台中的消息也让我们了解JavaScript的异步特性。请注意，最后一条消息“after promise”显示在已完成promise的结果_之前_。这表明语言将在promise被resolve时继续处理其余代码，然后再回来处理promise的结果。

## 链式调用多个 Promises

当需要一个接一个地执行多个异步任务时，Promises的优势就体现出来了。如果每个执行异步操作的函数都返回一个promise，我们可以将then()方法链式调用在一起，形成易于阅读的顺序代码。每个promise只有在前一个promise完成后才会开始。

例如，之前产生回调地狱的玩家登录游戏的操作，可以使用promise以更优雅的方式编写：

```javascript
login(userName)
  .then(user => getPlayerInfo(user.id))
  .then(info => loadGame(info))
  .catch(error => { throw error; });
```

语言的一些新增功能返回promise，你将在本书后面看到更多使用示例。

## 异步函数

异步函数被添加到ES2017规范中。这些函数由async关键字修饰，允许你像编写同步代码一样编写异步代码。这是通过在异步函数前使用await运算符实现的。这将函数的返回值包装在一个promise中，然后可以将其赋值给变量。在promise被resolve之前，不会执行下一行代码。

下面的示例展示了如何将loadGame()函数编写为异步函数：

```javascript
async function loadGame(userName) {
    try {
        const user = await login(userName);
        const info = await getPlayerInfo(user.id);
        // load the game using the returned info
    }
    catch (error) {
        throw error;
    }
}
```

在示例中，loadGame函数由async关键字修饰，意味着该函数将以异步方式运行。然后我们将过程的每个步骤包装在try块中，以便捕获任何错误。在这个块内，我们可以按预期处理的顺序编写每个步骤，因此我们首先将变量user赋值为login()函数的返回值。await运算符将确保在login()函数返回用户对象之前，不会执行下一行代码。getPlayerInfo()函数也由await运算符修饰。一旦该函数返回结果，它将被赋值给变量info，然后可以用来加载实际游戏。catch块用于处理可能发生的任何错误。

## 泛化函数

回调可用于构建更泛化的函数。与其编写大量特定函数，不如编写一个接受回调的函数。例如，让我们创建一个函数，它返回两个作为参数提供的值a和b之间的随机整数，或者如果只提供1个参数，它将返回1和所提供参数之间的随机整数：

```javascript
function random(a, b = 1) {
    // if only 1 argument is provided, we need to swap the
    // values of a and b
    if (b === 1) {
    [a, b] = [b, a];
    }
    return Math.floor((b - a + 1) * Math.random()) + a;
}

random(6);
// << 4

random(10, 20);
// << 13
```

这是一个抽象的示例，因为它将所有逻辑整洁地封装在函数内部。

我们可以重构这个函数，通过添加回调参数使其更通用，以便在返回随机数之前对其进行计算：

```javascript
function random(a, b, callback) {
    if (b === undefined) b = a, a = 1; // if only one argument
    // is supplied, assume the lower limit is 1
    const result = Math.floor((b - a + 1) * Math.random()) + a;
    if (callback) {
    result = callback(result);
    }
    return result;
}
```

现在我们有了一个函数，可以使用回调添加更多灵活性。

例如，我们可以使用本章前面的square()函数来生成1到100之间的随机平方数：

```javascript
function square(n) {
    return n * n;
}
random(1, 10, square);
// << 49
```

或者生成2到10之间的随机偶数：

```javascript
random(1, 5, (n) => 2 * n);
// << 8
```

请注意，在最后一个示例中，回调是一个匿名函数，它作为random()函数的参数之一内联定义。

## 返回函数的函数

我们刚刚看到，函数可以接受另一个函数作为参数（回调），但它们也可以返回一个函数。

下面的示例展示了一个名为returnHello()的函数，它返回一条“Hello World”消息：

```javascript
function returnHello() {
    console.log('returnHello() called');
    return function() {
    console.log('Hello World!');
    }
}
```

