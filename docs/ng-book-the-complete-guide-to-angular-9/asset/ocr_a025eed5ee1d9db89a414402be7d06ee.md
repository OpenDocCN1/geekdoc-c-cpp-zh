+   - OnDestroy
+   - DoCheck
+   - OnChanges
+   - AfterContentInit
+   - AfterContentChecked
+   - AfterViewInit
+   - AfterViewChecked

Using these hooks each follow a similar pattern:

In order to be notified about those events you

+   1. declare that your directive or component class implements the interface and then
+   2. declare the ng method of the hook (e.g. ngOnInit)

Every method name is ng plus the name of the hook. For example, for OnInit we declare the method ngOnInit, for AfterContentInit we declare ngAfterContentInit and so on.

When Angular knows that a component implements these functions, it will invoke them at the appropriate time.

Let's take a look at each hook individually and when we would use each of them.

It is actually not mandatory for the class to implement the interface, one could just create the method of the hook. But it is considered good practice32 and has benefits from strong typing and editor tooling.

# OnInit and OnDestroy

The OnInit hook is called when your directive properties have been initialized, and before any of the child directive properties are initialized.

32https://angular.io/docs/ts/latest/guide/lifecycle-hooks.html