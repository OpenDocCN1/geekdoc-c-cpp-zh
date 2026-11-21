```
code/built-in-directives/src/app/ng-class-example/ng-class-example.component.ts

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

And use the object directly:

```
code/built-in-directives/src/app/ng-class-example/ng-class-example.component.html

9 <div [ngClass]="classesObj">
10 Using object var. Border {{ classesObj.border ? "ON" : "OFF" }}
11 </div>
```

> Again, be careful when you have class names that contains dashes, like bordered-box. JavaScript requires that object-literal keys with dashes be quoted like a string, as in:

```
<div [ngClass]="{'bordered-box': false}">...</div>
```