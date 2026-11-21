```
code/upgrade/hybrid/src/app/app.js

.state('add', {
    template: "<add-pin></add-pin>",
    url: '/add',
    resolve: {
        'pins': function(PinsService) {
            return PinsService.pins();
        }
    }
})
```

# # Exposing an ng2 service to ng1

So far we've downgraded ng2 components to be used in ng2, and upgraded ng1 services to be used in ng2. But as our application start converting over to ng2, we'll probably start writing services in Typescript/ng2 that we'll want to expose to our ng1 code.

Let's create a simple service in ng2: an "analytics" service that will record events.

The idea is that we have an AnalyticsService in our app that we use to recordEvents. In reality, we're just going to console.log the event and store it in an array. But it gives us a chance to focus on what's important: describing how we share a ng2 service with ng1.

# ## Writing the AnalyticsService

Let's take a look at the AnalyticsService implementation: