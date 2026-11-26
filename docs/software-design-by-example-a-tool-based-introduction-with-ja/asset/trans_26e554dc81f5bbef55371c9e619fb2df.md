

并且 right.txt 包含：

```
write
some
code
```

然后：

```
node file-diff.js left.txt right.txt
```

将打印：

```
2 code
1 people
* some
* write
2 where
```

其中 1、2 和 * 表示行是仅在第一个文件中、仅在第二个文件中还是在两个文件中都存在。请注意，文件中行的顺序无关紧要。

提示：你可能希望使用 Set 类来存储行。

## 跟踪文件加载

假设我们使用 `fs` 库的 Promise 化版本加载 YAML 配置文件。这个测试程序中的打印语句会按什么顺序出现，为什么？

```
import fs from 'fs-extra-promise'
import yaml from 'js-yaml'

const test = async () => {
  const raw = await fs.readFileAsync('config.yml', 'utf-8')
  console.log('inside test, raw text', raw)
  const cooked = yaml.safeLoad(raw)
  console.log('inside test, cooked configuration', cooked)
  return cooked
}

const result = test()
console.log('outside test, result is', result.constructor.name)
result.then(something => console.log('outside test we have', something))
```

## 任意和全部

- 1. 添加一个方法 `Pledge.any`，它接收一个承诺数组，一旦数组中的某个承诺解决，就返回一个单一的 promise，该 promise 以该承诺的值解决。

- 2. 添加另一个方法 `Pledge.all`，它接收一个承诺数组，并返回一个单一的 promise，该 promise 解决为包含所有这些承诺最终值的数组。

这篇文章<sup>6</sup>可能会有所帮助。

## 单元测试

定义的术语：绝对误差，实际结果（测试的），断言，缓存，防御性编程，设计模式，动态加载，错误（测试中的），异常处理器，预期结果（测试的），探索性编程，失败（测试），夹具，全局变量，内省，生命周期，通过（测试），相对误差，副作用，单例模式，测试运行器，测试对象，抛出（异常），单元测试

在前两章中，我们编写了许多小程序，但并没有真正测试过其中任何一个。对于探索性编程来说，这没关系，但如果我们的软件将被使用而不仅仅是阅读，我们应该努力确保它能正常工作。

编写和运行单元测试的工具是一个很好的第一步。这样的工具应该：

- 查找包含测试的文件；
- 查找这些文件中的测试；
- 运行测试；
- 捕获它们的结果；以及
- 报告每个测试的结果及这些结果的摘要。

我们的设计受到 Mocha^1 和 Jest^2 等工具的启发，而这些工具又受到从 1980 年代开始为其他语言构建的工具的启发 [Meszaros2007; Tudose2020]。

### 4.1 我们应该如何构建单元测试？

与其他单元测试框架一样，每个测试都将是一个零参数函数，以便框架可以以相同的方式运行它们。每个测试将创建一个要测试的夹具，并使用断言将实际结果与预期结果进行比较。结果只能是以下之一：

- 通过：测试对象按预期工作。
- 失败：测试对象有问题。
- 错误：测试本身有问题，这意味着我们不知道测试对象是否正常工作。

为了实现这一点，我们需要一种方法来区分失败的测试和损坏的测试。我们的解决方案依赖于这样一个事实：异常是对象，并且程序可以使用内省来确定对象的类。如果测试抛出的异常类是 assert.AssertionError，那么我们将假设该异常来自我们在测试中作为检查放置的断言之一（图 4.1）。任何其他类型的断言都表明测试本身包含错误。

![](img/ef0b32257c91306664f4afb70f15ec6f_52_0.png)

图 4.1：运行可以通过、失败或包含错误的测试。

### 4.2 我们如何分离注册、执行和报告？

首先，让我们使用一些全局变量来记录测试及其结果：

```
// State of tests.
const HopeTests = []
let HopePass = 0
let HopeFail = 0
let HopeError = 0
```

我们不会立即运行测试，因为我们想用自己的异常处理器包装每个测试。相反，函数 hopeThat 将保存一条描述性消息和一个实现测试的回调函数，存储在 HopeTests 数组中。

```
// Record a single test for running later.
const hopeThat = (message, callback) => {
  HopeTests.push([message, callback])
}
```

**独立性**

因为我们将测试追加到数组中，所以它们将按照注册的顺序运行，但我们不应该依赖此顺序。每个单元测试都应该独立于其他所有测试工作，以便早期测试中的错误或失败不会影响后续测试的结果。

最后，函数 main 运行所有已注册的测试：

```
// Run all of the tests that have been asked for and report summary.
const main = () => {
  HopeTests.forEach(([message, test]) => {
    try {
      test()
      HopePass += 1
    } catch (e) {
      if (e instanceof assert.AssertionError) {
        HopeFail += 1
      } else {
        HopeError += 1
      }
    }
  })
  console.log('pass ${HopePass}')
  console.log('fail ${HopeFail}')
  console.log('error ${HopeError}')
}
```

如果测试在没有异常的情况下完成，则通过。如果测试内部的任何 `assert` 调用引发 `AssertionError`，则测试失败；如果引发任何其他异常，则为错误。运行完所有测试后，`main` 报告每种结果的数量。

让我们试一下：

```
// Something to test (doesn't handle zero properly).
const sign = (value) => {
  if (value < 0) {
    return -1
  } else {
    return 1
  }
}

// These two should pass.
hopeThat('Sign of negative is -1', () => assert(sign(-3) == -1))
hopeThat('Sign of positive is 1', () => assert(sign(19) == 1))

// This one should fail.
hopeThat('Sign of zero is 0', () => assert(sign(0) == 0))

// This one is an error.
hopeThat('Sign misspelled is error', () => assert(sgn(1) == 1))

// Call the main driver.
main()
```

```
pass 2
fail 1
error 1
```

这个简单的“框架”按预期工作，但：

- 1. 它不会告诉我们哪些测试通过了或失败了。
- 2. 那些全局变量应该以某种方式整合，以便清楚它们属于同一组。
- 3. 它不会自动发现测试。
- 4. 我们没有方法来测试那些应该引发 `AssertionError` 的内容。将断言放入代码以检查其行为是否正确称为**防御性编程**：这是一种良好的实践，但我们应该确保这些断言在应该失败时失败，就像我们应该不时测试烟雾探测器一样。

### 4.3 我们应该如何构建测试注册？

我们测试工具的下一个版本通过将测试机制放入一个类中，解决了原始版本中的前两个问题。它使用**单例设计模式**来确保该类只创建一个对象 [Osmani2017]。单例是一种管理属于同一组的全局变量的方法，就像我们用来记录测试及其结果的变量一样。额外的好处是，如果我们后来决定需要这些变量的多个副本，我们可以简单地构建更多类的实例。

文件 hope.js 定义了该类并导出其实例：

```
import assert from 'assert'
import caller from 'caller'

class Hope {
  constructor () {
    this.todo = []
    this.passes = []
    this.fails = []
    this.errors = []
  }

  test (comment, callback) {
    this.todo.push(`[${caller()}]:${comment}`, callback)
  }

  run () {
    this.todo.forEach(([comment, test]) => {
      try {
        test()
        this.passes.push(comment)
      } catch (e) {
        if (e instanceof assert.AssertionError) {
          this.fails.push(comment)
        } else {
          this.errors.push(comment)
        }
      }
    })
  }
}

export default new Hope()
```

此策略依赖于两点：

- 1. Node³ 在加载 JavaScript 模块时执行其中的代码，这意味着它会运行 new Hope() 并导出新创建的对象。
- 2. Node 缓存模块，因此无论导入多少次，给定模块只加载一次。这确保了 new Hope() 确实只被调用一次。

一旦程序导入了 hope，它就可以调用 Hope.test 来记录稍后执行的测试，并调用 Hope.run 来执行到目前为止注册的所有测试（图 4.2）。

