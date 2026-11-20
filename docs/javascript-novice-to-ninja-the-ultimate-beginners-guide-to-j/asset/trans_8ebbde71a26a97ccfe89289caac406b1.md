
可以使用方括号表示法访问属性：

```
supergirl[name];
<< 'Supergirl'
```

如果使用方括号表示法，可以使用符号作为键向对象添加新属性：

```
const realName = Symbol('real name');
supergirl[realName] = 'Kara Danvers';
<< 'Kara Danvers'
```

用于属性键的符号不仅限于由单个对象使用 - 任何其他对象都可以重复使用它们：

```
const daredevil = { [name]: 'Daredevil', [realName]: 'Matt Murdock' };
```

每个符号都有一个唯一值，这意味着将它们用作属性键可以避免任何命名冲突，如果您错误地为两个不同的属性键使用相同的值。在迄今为止看到的示例中，这可能不太可能发生，但如果您正在处理具有大量属性的对象，或者其他开发人员也在处理代码，则可能会出现问题。

## 调用方法

调用对象的方法时，也可以使用点表示法或方括号表示法。调用方法与调用函数相同，因此需要在方法名后放置括号：

```
superman.fly()
<< 'Up, up and away!'
```

```
superman['fly']()
<< 'Up, up and away!'
```

## 检查属性或方法是否存在

可以使用 `in` 运算符检查对象是否具有特定属性。例如，我们可以使用以下代码检查 `superman` 对象是否具有名为 `city` 的属性：

```
'city' in superman;
<< false
```

或者，您也可以检查属性或方法是否不返回 `undefined`：

```
superman.city !== undefined;
<< false
```

另一种方法是使用 `hasOwnProperty()` 方法。如前所述，对象可以从其他对象继承属性，因此所有对象都有一个名为 `hasOwnProperty()` 的方法。这可以用于检查对象是否具有其自身的属性，而不是从其他对象继承的属性：

```
superman.hasOwnProperty('city');
<< false
superman.hasOwnProperty('name');
<< true
```

此方法将 *仅* 返回属于该特定对象的任何属性，而使用 `in` 或 `!== undefined` 将返回 true，即使该属性是从其他对象继承的（继承将在第 12 章中介绍）。

## 查找对象的所有属性

可以使用 `for in` 循环遍历对象的所有属性和方法。例如，要将 superman 对象的所有属性记录到控制台，可以使用：

```
for(const key in superman) {
  console.log(key + ": " + superman[key]);
}
<< "name: Superman"
<< "real name: Clark Kent"
<< "height: 75"
<< "weight: 235"
<< "hero: true"
<< "villain: false"
<< "allies: Batman,Supergirl,Superboy"
<< "fly: function (){"
  console.log("Up, up and away!");
}
```

在此示例中，我们创建一个名为 key 的变量。然后遍历 superman 对象的属性，使用 key 记录属性名，并使用 superman[key] 查找每个属性的值。

为了确保仅返回对象的自身属性，可以先实现一个快速检查：

```
for(const key in superman) {
if(superman.hasOwnProperty(key)){
console.log(key + ": " + superman[key]);
}
}
```

以下方法将仅遍历对象的自身属性，因此不需要检查以确保忽略继承的属性。

Object.keys() 方法将返回作为参数提供的任何对象的所有键的数组。然后可以遍历此数组以访问对象的所有键：

```
for(const key of Object.keys(superman)) {
  console.log(key);
}
<< name
real name
height
weight
hero
villain
allies
fly
```

ES2017 还添加了 Object.values()，其工作方式相同，但返回对象所有值的数组：

```
for(const value of Object.values(superman)) {
  console.log(value);
}
<< Superman
Clark Kent
75
235
true
false
[ 'Batman', 'Supergirl', 'Superboy' ]
[Function: fly]
```

Object.entries() 也是 ES2017 的一部分，并返回键值对数组。这些键值对以数组形式返回，但可以使用以下表示法进行解构并单独访问：

```
for(const [key,value] of Object.entries(superman)) {
console.log(`${key}: ${value}`);
}
<< name: Superman
real name: Clark Kent
height: 75
weight: 235
hero: true
villain: false
allies: [ 'Batman', 'Supergirl', 'Superboy' ]
fly: [Function: fly]
```

## 添加属性

可以在程序中随时向对象添加新属性和方法。只需将值分配给新属性即可。例如，如果我们想向 superman 对象添加一个新的 city 属性，可以这样做：

```
superman.city = 'Metropolis';
<< 'Metropolis'
```

现在如果我们查看 superman 对象，可以看到它有一个 city 属性：

```
superman
<< { name: 'Superman',
'real name': 'Clark Kent',
height: 75,
weight: 235,
hero: true,
villain: false,
allies: [ 'Batman', 'Supergirl', 'Superboy' ],
fly: [Function: fly]
city: 'Metropolis' }
```

需要注意的是，属性不一定总是按输入顺序出现。对象不是像数组、集或映射那样的有序列表，因此您绝不应该依赖属性按特定顺序排列。

## 更改属性

可以随时使用赋值更改对象属性的值。例如，我们可以像这样更改 "real name" 属性的值：

```
superman['real name'] = 'Kal-El';
<< 'Kal-El'
```

可以通过查看对象来检查更新是否已生效：

```
superman
<< { 'allies': ['Batman', 'Supergirl', 'Superboy'],
  'city': 'Metropolis', 'fly': function () {
  console.log('Up, up and away!');
  }, "height": 75, 'hero': true, 'name': 'Superman', 'real name': 'Kal-El', 'villain': false, 'weight': 235 }
```

## 删除属性

可以使用 `delete` 运算符从对象中删除任何属性。例如，如果我们想从 superman 对象中删除 `fly` 方法，可以输入以下内容：

```
delete superman.fly
<< true
```

现在如果我们查看 superman 对象，可以看到超人已失去飞行能力：

```
superman
<< { 'allies': [ 'Batman', 'Supergirl', 'Superboy' ],
  'city': 'Metropolis', 'real name': 'Kal-El', 'villain': false,
  'weight': 235 }
```

## 嵌套对象

对象甚至可以包含其他对象。这些称为嵌套对象。以下是一个包含其他对象列表的对象示例。它已分配给变量 jla：

```
const jla = {
superman: { realName: 'Clark Kent' },
batman: { realName: 'Bruce Wayne' },
wonderWoman: { realName: 'Diana Prince' },
flash: { realName: 'Barry Allen' },
aquaman: { realName: 'Arthur Curry' },
}
```

可以按顺序引用每个属性名，使用点表示法或方括号表示法来访问嵌套对象中的值：

```
jla.wonderWoman.realName
<< "Diana Prince"
jla['flash']['realName']
<< "Barry Allen"
```

甚至可以混合使用不同的表示法：

```
jla.aquaman['realName']
<< "Arthur Curry"
```

## 对象按引用复制

需要理解的一个重要概念是，对象是按引用分配的。这意味着如果将变量分配给已存在的对象，它将简单地指向内存中完全相同的空间。因此，使用任何引用所做的更改都会影响同一个对象。

在以下示例中，我们创建一个名为 thor 的新对象来代表强大的索尔，并制作一个名为 cloneThor 的副本：

```
const thor = { name: 'Thor'
// more properties here
};

const cloneThor = thor;
```

变量 cloneThor 现在拥有与 thor 对象完全相同的属性。问题是，我们并没有创建 thor 的副本对象；变量 cloneThor 和 thor 都引用完全相同的对象！

如果我们更改 cloneThor 的 name 属性，可以看到这一点：

```
cloneThor.name = 'Clor';
```

现在如果我们检查 thor 对象的 name 属性值，会发现一个问题：

```
thor.name
<< 'Clor'
```

更改 cloneThor 的 name 属性也导致 thor 的 name 属性发生变化。这是因为变量 thor 和 cloneThor 都指向内存中的同一个对象。对任何变量所做的更改都会影响另一个变量。

当使用原始值而不是对象时，不会发生这种情况，如以下示例所示：

```
a = 1;
b = a;
```
