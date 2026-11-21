```
12 changeDetection: ChangeDetectionStrategy.OnPush,
13 template: `
14 <div>
15 <div>Total items: {{counter}}</div>
16 </div>
17 `,
18 })
19 export class ObservableChangeDetectionComponent implements OnInit {
20 @Input() items: Observable<number>;
21 counter = 0;
22
23 constructor(private changeDetector: ChangeDetectorRef) {
24 }
25
26 ngOnInit() {
27 this.items.subscribe((v) => {
28 console.log('got value', v);
29 this.counter++;
30 if (this.counter % 5 === 0) {
31 this.changeDetector.markForCheck();
32 }
33 },
34 null,
35 () => {
36 this.changeDetector.markForCheck();
37 });
38 }
39 }
```

Let's break down the code a bit so we can make sure we understand. First, we're declaring the component to take items as the input attribute and to use the OnPush detection strategy: