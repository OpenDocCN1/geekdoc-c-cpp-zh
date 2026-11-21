```
33   }
34   ],
35   declarations: []
36 })
37 export class AnalyticsDemoModule {}
```

Here in providers we're using the syntax:

```
providers: [
  { provide: AnalyticsService, useFactory: () => ... }
]
```

useFactory takes a function and whatever this function returns will be injected.

Also note that we provide AnalyticsService. Again, when we use provide this way, we're using the class AnalyticsService as the identifying token of what we're going to inject. (If you wanted to be confusing, you could use a completely separate class, or less-confusingly, a string.)

In useFactory we're creating an AnalyticsImplementation object that has one function: recordEvent. recordEvent is where we could, in theory, configure what happens when an event is recorded. Again, in a real app this would probably send an event to Google Analytics or a custom event logging software.

Lastly, we instantiate our AnalyticsService and return it.

# Factory Dependencies

Using a factory is the most powerful way to create injectables, because we can do whatever we want within the factory function. Sometimes our factory function will have dependencies of it's own.

Say that we wanted to configure our AnalyticsImplementation to make an HTTP request to a particular URL. In order to do this we'd need:

+   * The Angular HttpClient client and
+   * Our API_URL value

Here's how we could set that up: