architecture relies on observables. In these cases, Angular provides mechanisms for configuring the change detection system so that you get very fast performance.

The first way to change the change detector behavior is by telling a component that it should only be checked if one of its input values change.

To recap, an input value is an attribute your component receives from the outside world. For instance, in this code:

```
class Person {
  constructor(public name: string, public age: string) {}
}

@Component({
  selector: 'mycomp',
  template: `
    <div>
      <span class="name">{{ person.name }}</span>
      is {{ person.age }} years old.
    </div>
  `
})
class MyComp {
  @Input() person: Person;
}
```

We have person as an input attribute. Now, if we want to make this component change only when its input attribute changes, we just need to change the change detection strategy, by setting its changeDetection attribute to ChangeDetectionStrategy.OnPush.

> By the way, if you're curious, the default value for changeDetection is ChangeDetectionStrategy.Default.

Let's write a small experiment with two components. The first one will use the default change detection behavior and the other will use the OnPush strategy: