To better understand this, let's write another component that logs to the console during each life cycle hook. It will also have a counter that we can increment by clicking a button:

# code/advanced-components/src/app/lifecycle/all-hooks/all-hooks.component.ts

```
import {
  Component,
  OnInit,
  OnDestroy,
  DoCheck,
  OnChanges,
  AfterContentInit,
  AfterContentChecked,
  AfterViewInit,
  AfterViewChecked
} from '@angular/core';

@Component({
  selector: 'app-all-hooks',
  templateUrl: './all-hooks.component.html'
})

export class AllHooksComponent implements OnInit,
  OnDestroy, DoCheck,
  OnChanges, AfterContentInit,
  AfterContentChecked, AfterViewInit,
  AfterViewChecked {
  counter: number;

  constructor() {
    console.log('AllHooksComponent ------- [constructor]');
    this.counter = 1;
  }

  ngOnInit() {
    console.log('AllHooksComponent - OnInit');
  }

  ngOnDestroy() {
    console.log('AllHooksComponent - OnDestroy');
  }

  ngDoCheck() {
    console.log('AllHooksComponent - DoCheck');
  }
}
```