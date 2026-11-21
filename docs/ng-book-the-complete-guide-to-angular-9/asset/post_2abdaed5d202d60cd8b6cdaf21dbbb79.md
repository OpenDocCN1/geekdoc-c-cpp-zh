
```
// Angular will inject the singleton instance of 'UserService' here.
// We set it as a property with 'private'.
constructor(private userService: UserService) {
// empty because we don't have to do anything else!
}

// below is the same...
signIn(): void {
// when we sign in, set the user
// this mimics filling out a login form
this.userService.setUser({
name: 'Nate Murray'
});

// now **read** the user name from the service
this.userName = this.userService.getUser().name;
console.log('User name is: ', this.userName);
}
```

Notice in the constructor above that we have made userService: UserService an argument to the UserDemoComponent. When this component is created on our page **Angular will resolve and inject the UserService singleton**. What's great about this is that because Angular is managing the instance, we don't have to worry about doing it ourselves. Every class that injects the UserService will receive the same singleton.

## Providers are the Key

It's important to know that when we put the UserService on the constructor of the UserDemoComponent, Angular knows what to inject (and how) **because we listed UserService in the providers key of our NgModule.**

It does not inject arbitrary classes. You **must** configure an NgModule for DI to work.

We've been talking a lot about Singleton services, but we can inject things in lots of other ways. Let's take a look.

### Providers

There are several ways we can configure resolving injected dependencies in Angular. For instance we can:

- Inject a (singleton) instance of a class (as we've seen)
- Inject a value
- Call any function and inject the return value of that function

Let's look into detail at how we create each one:

### Using a Class

As we've discussed, injecting a singleton instance of a class is probably the most common type of injection.

When we put the class itself into the list of providers like this:

```
providers: [UserService];
```

This tells Angular that we want to provide a singleton instance of UserService whenever UserService is injected. Because this pattern is so common, the class by itself is actually shorthand notation for the following, equivalent configuration:

```
providers: [{ provide: UserService, useClass: UserService }];
```

What's interesting to note is that the object configuration with provide takes two keys, provide is the token that we use to identify the injection and the second useClass is how and what to inject.

Here we're mapping the UserService class to the UserService token. In this case, the name of the class and the token match. This is the common case, but know that the token and the injected thing aren't required to have the same name.

As we've seen above, in this case the injector will create a singleton behind the scenes and return the same instance every time we inject it. Of course, the first time it is injected, the singleton hasn't been instantiated yet, so when creating the UserService instance for the first time, the DI system will trigger the class constructor method.

### Using a Value

Another way we can use DI is to provide a value, much like we might use a global constant. For instance, we might configure an API Endpoint URL depending on the environment.

To do this, in our NgModule providers, we use the key useValue:

```
providers: [{ provide: "API_URL", useValue: "http://my.api.com/v1" }];
```

Above, for the provide token we're using a string of API_URL. If we use a string for the provide value, Angular can't infer which dependency we're resolving by the type. For instance we can't write:

```
// doesn't work - anti-example
export class AnalyticsDemoComponent {
  constructor(@apiUrl: "API_URL") {
    // <--- this isn't a type, just a string
    // ---- this isn't a type, just a string
    // if we put 'string' that is ambiguous
  }
}
```

So what can we do? In this case, we'll use the @Inject() decorator like this:

```
import { Inject } from "@angular/core";
export class AnalyticsDemoComponent {
  constructor(@Inject("API_URL") apiUrl: string) {
    // works! do something w/ apiUrl
  }
}
```

Now that we know how to do simple values with useValue and Singleton classes with useClass, we're ready to talk about the more advanced case: writing configurable services using factories.

### Configurable Services

In the case of the UserService, no arguments are required for the constructor. But what happens if a service's constructor requires arguments? We can implement this by using a factory which is a function that can return any object when injected.

For instance, let's say we're writing a library for recording user analytics (that is, keeping a record of events of actions a user took on the page). In this scenario, we want to have an AnalyticsService with a catch: the AnalyticsService should define the interface for recording events, but not the implementation for handling the event.

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_228_0.png)

### Tracking Analytics on the events

Our user may, for instance, want to record these metrics with Google Analytics or they may want to use Optimizely, or some other in-house solution. Let's write an injectable AnalyticsService which can take an implementation configuration.

First, a couple of definitions. Let's define a Metric:

```
code/dependency-injection/src/app/analytics-demo/analytics-demo.interface.ts

export interface Metric {
  eventName: string;
  scope: string;
}
```

A Metric will store an eventName and a scope. We could use this for say, when the user nate logs-in the eventName could be loggedIn and the scope would be nate.

```
// just an example
let metric: Metric = {
  eventName: "loggedIn",
  scope: "nate"
};
```

This way we could, in theory, count the number of user logins by counting the events with eventName loggedIn and count the number of times the specific user nate logged in by counting the loggedIn events with user nate.

We also need to define what an analytics implementation would look like:

```
code/dependency-injection/src/app/analytics-demo/analytics-demo.interface.ts

export interface AnalyticsImplementation {
  recordEvent(metric: Metric): void;
}
```

Here we define an AnalyticsImplementation interface to have one function: recordEvent which takes a Metric as an argument.

Now let's define the AnalyticsService:

```
code/dependency-injection/src/app/services/analytics.service.ts

import { Injectable } from '@angular/core';
import {
  Metric,
  AnalyticsImplementation
} from './../../analytics-demo/analytics-demo.interface';

@Injectable()
export class AnalyticsService {
  constructor(private implementation: AnalyticsImplementation) {
  }

  record(metric: Metric): void {
    this.implementation.recordEvent(metric);
  }
}
```

Above our AnalyticsService defines one method: record which accepts a Metric and then passes it on to the implementation.

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_230_0.png)

Of course, this AnalyticsService is a bit trivial and in this case, we probably wouldn't need the indirection. But this same pattern could be used in the case where you had a more advanced AnalyticsService. For instance, we could add middleware or broadcast to several implementations.

Notice how its constructor method takes a phrase as a parameter? If we try to use the "regular" useClass injection mechanism we would see an error on the browser like:

> Cannot resolve all parameters for AnalyticsService.

This happens because we didn't provide the injector with the implementation necessary for the constructor. In order to resolve this problem, we need to configure the provider to use a factory.

### Using a Factory

So to use our AnalyticsService, we need to:

- create an implementation that conforms to AnalyticsImplementation and
- add it to providers with useFactory

Here's how:

```
code/dependency-injection/src/app/analytics-demo/analytics-demo.module.1.ts

import { NgModule } from '@angular/core';
import { CommonModule } from '@angular/common';
import {
  Metric,
  AnalyticsImplementation
} from './analytics-demo.interface';
import { AnalyticsService } from './services/analytics.service';

@NgModule({
  imports: [
    CommonModule
  ],
  providers: [
    {
    // 'AnalyticsService' is the _token_ we use to inject
    // note, the token is the class, but it's just used as an identifier!
    provide: AnalyticsService,
    // useFactory is a function - whatever is returned from this function
    // will be injected
    useFactory() {
      // create an implementation that will log the event
      const loggingImplementation: AnalyticsImplementation = {
        recordEvent: (metric: Metric): void => {
          console.log('The metric is:', metric);
        },
      };

      // create our new 'AnalyticsService' with the implementation
      return new AnalyticsService(loggingImplementation);
    }
  ]
})
```
