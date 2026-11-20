

请注意，两个代码块都包含一个名为 name 的变量，但模块之间不会相互干扰。这是一种将程序部分分离为离散部分的有用方法，尤其是用于测试目的。

同样，在 ES6 中，只需将代码的不同部分放入块中即可实现这一点。ES6 还支持一种更强大的模块模式，将在第 15 章中介绍。

## 自定义并重写自身的函数

JavaScript 的动态特性意味着函数不仅可以调用自身，还可以定义自身，甚至重新定义自身。这是通过将匿名函数赋值给与函数同名的变量来实现的。

请考虑以下函数：

```
function party(){
console.log('Wow this is amazing!');
party = function(){
console.log('Been there, got the T-Shirt');
}
}
```

这会在控制台记录一条消息，然后重新定义自身以在控制台记录另一条消息。当函数被调用一次后，它的行为就好像是这样定义的：

```
function party() {
console.log('Been there, got the T-Shirt');
}
```

第一次之后每次调用函数时，都会记录消息“Been there, got the T-Shirt”：

```
party();
<< 'Wow this is amazing!'

party();
<< 'Been there, got the T-Shirt'

party();
<< 'Been there, got the T-Shirt'
```

如果函数也被赋值给另一个变量，该变量将保留原始函数定义且不会被重写。这是因为原始函数被赋值给一个变量，然后在函数内部，一个与函数同名的变量被赋值给另一个函数。如果我们创建一个名为 beachParty 的变量，在 party() 函数第一次被调用和重新定义之前将其赋值给 party() 函数，就可以看到这种情况的示例：

```
function party(){
  console.log('Wow this is amazing!');
  party = function(){
    console.log('Been there, got the T-Shirt');
  }
}

const beachParty = party; // note that the party function has not been invoked

beachParty(); // the party() function has now been redefined, even though it hasn't been called explicitly
<< 'Wow this is amazing!'

party();
<< 'Been there, got the T-Shirt'

beachParty(); // but this function hasn't been redefined
<< 'Wow this is amazing!'

beachParty(); // no matter how many times this is called it will remain the same
<< "Wow this is amazing!"
```

## 丢失属性

如果函数之前设置了任何属性，当函数重新定义自身时，这些属性将丢失。在前面的示例中，我们可以设置一个 `music` 属性，并查看函数被调用并重新定义后它不再存在：

```
function party() {
  console.log('Wow this is amazing!');
  party = function() {
    console.log('Been there, got the T-Shirt');
  }
}

party.music = 'Classical Jazz'; // set a property of the function

party();
<< "Wow this is amazing!"

party.music; // function has now been redefined, so the property doesn't exist
<< undefined
```

这被称为**惰性定义模式**，通常在首次调用时需要一些初始化代码时使用。这意味着初始化可以在首次调用时完成，然后函数可以被重新定义为你希望它在每次后续调用时的样子。

## 初始化时分支

这种技术可以与我们在上一章讨论的特性检测结合使用，创建能够重写自身的函数，称为初始化时分支。这使得函数能够在浏览器中更有效地工作，并避免每次调用时都检查特性。

让我们以我们虚构的 unicorn 对象为例，它尚未在所有浏览器中获得完全支持。在上一章中，我们探讨了如何使用特性检测来检查是否支持它。现在我们可以更进一步：我们可以根据是否支持某些方法来定义函数。这意味着我们只需要在函数首次被调用时检查支持情况：

```
function ride(){
  if (window.unicorn) {
    ride = function(){
    // some code that uses the brand new and sparkly unicorn methods
    return 'Riding on a unicorn is the best!';
    }
  } else {
    ride = function(){
    // some code that uses the older pony methods
    return 'Riding on a pony is still pretty good';
    }
  }
  return ride();
}
```

在检查 `window.unicorn` 对象是否存在（通过检查它是否为真值）后，我们根据结果重写了 `ride()` 函数。在函数末尾，我们再次调用它，以便现在调用重写后的函数并返回相关值。需要注意的是，函数第一次会被调用两次，尽管每次后续调用都会变得更高效。让我们来看看它是如何工作的：

```
ride(); // the function rewrites itself, then calls itself
<< 'Riding on a pony is still pretty good'
```

函数被调用后，会根据浏览器的功能进行重写。我们可以通过在不调用函数的情况下检查它来验证这一点：

```
ride
<< function ride() {
return 'Riding on a pony is still pretty good';
}
```

这是一种有用的模式，可在函数首次被调用时对其进行初始化，以针对所使用的浏览器进行优化。

## 递归函数

递归函数是指在满足某个条件之前会调用自身的函数。在涉及迭代过程时，它是一个有用的工具。一个常见的例子是计算数字阶乘¹的函数：

```
function factorial(n) {
if (n === 0) {
return 1;
} else {
return n * factorial(n - 1);
}
}
```

如果将 0 作为参数提供，该函数将返回 1（0 的阶乘是 1），否则它将把参数乘以用参数减 1 调用自身的结果。函数将继续调用自身，直到参数为 0 并返回 1。这将导致 1、2、3 以及直到原始参数的所有数字相乘。

数学世界中的另一个例子是 Collatz 猜想²。这是一个简单易述但至今尚未解决的问题。它涉及取任何正整数并遵循以下规则：

- 如果数字是偶数，将其除以二
- 如果数字是奇数，将其乘以三并加一

例如，如果我们从数字 18 开始，将得到以下序列：

18, 9, 28, 14, 7, 22, 11, 34, 17, 52, 26, 13, 40, 20, 10, 5, 16, 8, 4, 2, 1, 4, 2, 1, ...

如你所见，序列在末尾陷入循环，循环经过“4,2,1”。Collatz 猜想指出，每个正整数都将创建一个以此循环结束的序列。这已针对高达 5 x 2^60 的所有数字进行了验证，但没有证明它对于高于此的所有整数都会继续成立。为了测试该猜想，我们可以编写一个使用递归的函数，不断调用自身直到达到值 1（因为我们希望我们的函数避免在末尾陷入递归循环！）：

```
function collatz(n, sequence=[n]) {
if (n === 1) {
return `Sequence took ${sequence.length} steps. It was ${sequence}`;
}

if (n%2 === 0) {
n = n/2;
} else {
n = 3*n + 1;
}

return collatz(n, [...sequence,n]);
}
```

此函数接受一个数字作为参数，以及另一个名为 sequence 的参数，其默认值为包含第一个参数的数组。第二个参数仅在函数递归调用自身时使用。

函数首先测试 n 是否等于 1。如果是，函数将返回一条消息，说明用了多少步。如果尚未达到 1，它会检查 n 的值是偶数（在这种情况下将其除以 2）还是奇数（在这种情况下将其乘以 3 然后加 1）。然后函数调用自身，并提供

