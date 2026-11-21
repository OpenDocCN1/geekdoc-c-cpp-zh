

`code/built-in-directives/src/app/ng-switch-example/ng-switch-example.component.html`

```html
1 <H4 class="ui horizontal divider header">
2 Current choice is {{ choice }}
3 </H4>
4 
5 <div class="ui raised segment">
6 <ul [ngSwitch]="choice">
7 <li *ngSwitchCase="'1'">First choice</li>
8 <li *ngSwitchCase="'2'">Second choice</li>
9 <li *ngSwitchCase="'3'">Third choice</li>
10 <li *ngSwitchCase="'4'">Fourth choice</li>
11 <li *ngSwitchCase="'2'">Second choice, again</li>
12 <li *ngSwitchDefault>Default choice</li>
13 </ul>
14 </div>
15 
16 <div style="margin-top: 20px;">
17 <button class="ui primary button" (click)="nextChoice()">
18 Next choice
19 </button>
20 </div>
```

在上面的示例中，当 choice 为 2 时，第二个和第五个 li 元素都会被渲染。

## NgStyle

使用 NgStyle 指令，您可以从 Angular 表达式设置给定 DOM 元素的 CSS 属性。

使用此指令的最简单方法是将 [style.<cssproperty>] 设置为 "value"。例如：

`code/built-in-directives/src/app/ng-style-example/ng-style-example.component.html`

```html
<div [style.background-color]="'yellow'">
  Uses fixed yellow background
</div>
```

此代码片段使用 NgStyle 指令将 background-color CSS 属性设置为字符串 'yellow'。

设置固定值的另一种方法是使用 NgStyle 属性，并为要设置的每个属性使用键值对，如下所示：

`code/built-in-directives/src/app/ng-style-example/ng-style-example.component.html`

```html
<div [ngStyle]="{color: 'white', 'background-color': 'blue'}">
  Uses fixed white text on blue background
</div>
```

> 请注意，在 ng-style 规范中，我们在 background-color 周围使用了单引号，但在 color 周围没有。为什么呢？嗯，传递给 ng-style 的参数是一个 JavaScript 对象，color 是一个有效的键，无需加引号。然而，对于 background-color，连字符字符在对象键中是不允许的，除非它是字符串，因此我们必须为其加引号。通常，我会尽可能在对象键中省略引号，只有在不得不加引号时才加引号。

在这里，我们同时设置 color 和 background-color 属性。

但 NgStyle 指令的真正威力在于使用动态值。

在我们的示例中，我们定义了两个输入框和一个应用设置按钮：

`code/built-in-directives/src/app/ng-style-example/ng-style-example.component.html`

```html
56 <div class="ui input">
57 <input type="text" name="color" value="{{color}}" #colorinput>
58 </div>
59
60 <div class="ui input">
61 <input type="text" name="fontSize" value="{{fontSize}}" #fontinput>
62 </div>
63
64 <button class="ui primary button" (click)="apply(colorinput.value, fontinput.value)">
65 Apply settings
66 </button>
```

然后使用它们的值为三个元素设置 CSS 属性。

在第一个元素上，我们根据输入值设置字体大小：

`code/built-in-directives/src/app/ng-style-example/ng-style-example.component.html`

```html
21 <div>
22 <span [ngStyle]="{color: 'red'}" [style.font-size.px]="fontSize">
23 red text
24 </span>
25 </div>
```

需要注意的是，在适当的地方必须指定单位。例如，将 font-size 设置为 12 不是有效的 CSS，我们必须指定单位，如 12px 或 1.2em。Angular 提供了一种方便的语法来指定单位：这里我们使用了 [style.font-size.px] 表示法。

.px 后缀表示我们以像素为单位设置 font-size 属性值。您可以轻松地将其替换为 [style.font-size.em] 以使用 em 表示字体大小，或使用 [style.font-size.%] 以百分比表示。

其他两个元素使用 #colorinput 来设置文本和背景颜色：

`code/built-in-directives/src/app/ng-style-example/ng-style-example.component.html`

```html
33 <h4 class="ui horizontal divider header">
34   ngStyle with object property from variable
35 </h4>
36
37 <div>
38   <span [ngStyle]="{'color: color'}">
39     {{ color }} text
40   </span>
41 </div>
42
43 <h4 class="ui horizontal divider header">
44   style from variable
45 </h4>
46
47 <div [style.background-color]="color"
48     style="'color: white,'">
49     {{ color }} background
50 </div>
```

这样，当我们单击应用设置按钮时，会调用一个方法来设置新值：

`code/built-in-directives/src/app/ng-style-example/ng-style-example.component.ts`

```ts
32 apply(color: string, fontSize: number): void {
33   this.color = color;
34   this.fontSize = fontSize;
35 }
```

这样一来，颜色和字体大小都将使用 NgStyle 指令应用到元素上。

## NgClass

NgClass 指令（在 HTML 模板中由 ngClass 属性表示）允许您动态设置和更改给定 DOM 元素的 CSS 类。

使用此指令的第一种方法是传入一个对象字面量。该对象的键应为类名，值应为真值/假值，以指示是否应用该类。

假设我们有一个名为 bordered 的 CSS 类，它为元素添加虚线黑色边框：

`code/built-in-directives/src/styles.css`

```css
.bordered {
  border: 1px dashed black;
  background-color: #eee;
}
```

让我们添加两个 div 元素：一个始终带有 bordered 类（因此始终有边框），另一个永远不带有它：

`code/built-in-directives/src/app/ng-class-example/ng-class-example.component.html`

```html
<div [ngClass]="{'bordered': false}">This is never bordered</div>
<div [ngClass]="{'bordered': true}">This is always bordered</div>
```

如预期，这两个 div 的渲染效果如下：

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_171_0.png)

当然，使用 NgClass 指令使类分配动态化要有用得多。

要使其动态化，我们将变量作为对象值的值，如下所示：

`code/built-in-directives/src/app/ng-class-example/ng-class-example.component.html`

```html
<div [ngClass]="{'bordered': isBordered}">
  Using object literal. Border [{isBordered ? 'ON' : 'OFF'}]
</div>
```

或者，我们可以在组件中定义一个 classesObj 对象：

`code/built-in-directives/src/app/ng-class-example/ng-class-example.component.ts`

```ts
3 @Component({
4 selector: 'app-ng-class-example',
5 templateUrl: './ng-class-example.component.html'
6 })
7 export class NgClassExampleComponent implements OnInit {
8 isOrdered: boolean;
9 classesObj: Object;
10 classList: string[];
11
12 constructor() {
13
14 }
15
16 ngOnInit() {
17 this.isOrdered = true;
18 this.classList = ['blue', 'round'];
19 this.toggleBorder();
20 }
21
22 toggleBorder(): void {
23 this.isOrdered = !this.isOrdered;
24 this.classesObj = {
25 bordered: this.isOrdered
26 };
27 }
```

并直接使用该对象：

`code/built-in-directives/src/app/ng-class-example/ng-class-example.component.html`

```html
9 <div [ngClass]="classesObj">
10 Using object var. Border {{ classesObj.border ? "ON" : "OFF" }}
11 </div>
```

> 再次提醒，当类名包含连字符（如 bordered-box）时要小心。JavaScript 要求带连字符的对象字面量的键必须像字符串一样加引号，如下所示：

```html
<div [ngClass]="{'bordered-box': false}">...</div>
```

我们还可以使用类名列表来指定应添加到元素的类名。为此，我们可以传入一个数组字面量：

`code/built-in-directives/src/app/ng-class-example/ng-class-example.component.html`

```html
31 <div class="base" [ngClass]="['blue', 'round']">
32 This will always have a blue background and
33 round corners
34 </div>
```

或者将数组值分配给组件中的属性：

```ts
this.classList = ['blue', 'round'];
```

并传入它：

`code/built-in-directives/src/app/ng-class-example/ng-class-example.component.html`

```html
36 <div class="base" [ngClass]="classList">
37 This is ([ classList.indexOf('blue') > -1 ? "" : "NOT" ]) blue
38 and ([ classList.indexOf('round') > -1 ? "" : "NOT" ]) round
39 </div>
```

在最后一个示例中，[ngClass] 赋值与 HTML class 属性分配的现有值一起工作。

添加到元素的最终类将始终是常规 class HTML 属性提供的类与 [class] 指令评估结果的集合。

在此示例中：

`code/built-in-directives/src/app/ng-class-example/ng-class-example.component.html`

```html
31 <div class="base" [ngClass]="['blue', 'round']">
32 This will always have a blue background and
33 round corners
34 </div>
```

