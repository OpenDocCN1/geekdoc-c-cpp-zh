
autoWatch: true,
browsers: ['Chrome'],
singleRun: false
};
if (process.env.TRAVIS) {
  configuration.customLaunchers = {
    Chrome_travis_ci: {
      base: 'Chrome',
      flags: ['--no-sandbox']
    }
  };
  configuration.browsers = ['Chrome_travis_ci'];
}
config.set(configuration);
});

Don't worry too much about this file's contents right now, just keep in mind a few things about it:

- sets PhantomJS as the target testing browser;
- uses Jasmine karma framework for testing;
- uses a WebPack bundle called test.bundle.js that basically wraps all our testing and app code;

The next step is to create a new test folder to hold our test files.

```
mkdir test
```

## Testing Services and HTTP

Services in Angular start out their life as plain classes. In one sense, this makes our services easy to test because we can sometimes test them directly without using Angular.

With Karma configuration done, let's start testing the SpotifyService class. If we remember, this service works by interacting with the Spotify API to retrieve album, track and artist information.

Inside the test folder, let's create a service subfolder where all our service tests will go. Finally, let's create our first test file inside it, called spotify.service.spec.ts.

Now we can start putting this test file together. The first thing we need to do is import the test helpers from the @angular/core/Testing package:

```
code/routes/music/src/app/spotify.service.spec.ts

1 import { inject, fakeAsync, tick, TestBed } from "@angular/core/testing";
```

Next, we'll import a couple more classes:

```
code/routes/music/src/app/spotify.service.spec.ts

2 import {
3   HttpTestingController,
4   HttpClientTestingModule
5 } from "@angular/common/http/testing";
6 import {
7   HttpClient,
8   HttpBackend,
9   HttpRequest,
10  HttpResponse,
11  HttpHandler
12 } from "@angular/common/http";
```

Since our service uses HTTP requests, we'll import the HttpTestingController class from @angular/common/http/testing package. This class will help us set expectations and verify HTTP requests.

The last thing we need to import is the class we're testing:

```
code/routes/music/src/app/spotify.service.spec.ts

14 import { SpotifyService } from "./spotify.service";
```

## HTTP Considerations

We could start writing our tests right now, but during each test execution we would be calling out and hitting the Spotify server. This is far from ideal for two reasons:

- HTTP requests are relatively slow and as our test suite grows, we’d notice it takes longer and longer to run all of the tests.
- Spotify’s API has a quota, and if our whole team is running the tests, we might use up our API call resources needlessly
- If we are offline or if Spotify is down or inaccessible our tests would start breaking, even though our code might technically be correct

This is a good hint when writing unit tests: isolate everything that you don’t control before testing.

In our case, this piece is the Spotify service. The solution is that we will replace the HTTP request with something that would behave like it, but will **not hit the real Spotify server.**

Doing this in the testing world is called **mocking** a dependency. They are sometimes also called **stubbing** a dependency.

> You can read more about the difference between Mocks and Stubs in this article Mocks are not Stubs 136

Let’s pretend we’re writing code that depends on a given Car class.

This class has a bunch of methods: you can start a car instance, stop it, park it and getSpeed of that car.

Let’s see how we could use stubs and mocks to write tests that depend on this class.

## Stubs

Stubs are objects we create on the fly, with a subset of the behaviors our dependency has.

Let’s write a test that just interacts with the start method of the class.

You could create a stub of that Car class on-the-fly and inject that into the class you’re testing:

```
describe("Speedtrap", function() {
  it("tickets a car at more than 60mph", function() {
    var stubCar = {
      getSpeed: function() {
        return 61;
      }
    };

    var speedTrap = new SpeedTrap(stubCar);
    speedTrap.ticketCount = 0;
    speedTrap.checkSpeed();
    expect(speedTrap.ticketCount).toEqual(1);
  });
});
```

This would be a typical case for using a stub and we'd probably only use it locally to that test.

## Mocks

Mocks in our case will be a more complete representation of objects, that overrides parts or all of the behavior of the dependency. Mocks can, and most of the time will be reused by more than one test across our suite.

They will also be used sometimes to assert that given methods were called the way they were supposed to be called.

One example of a mock version of our Car class would be:

```
class MockCar {
  startCallCount: number = 0;

  start() {
    this.startCallCount++;
  }
}
```

And it would be used to write another test like this:

```
describe("CarRemote", function() {
  it("starts the car when the start key is held", function() {
    var car = new MockCar();
    var remote = new CarRemote();
    remote.holdButton("start");
    expect(car.startCallCount).toEqual(1);
  });
});
```

The biggest difference between a mock and a stub is that:

- a stub provides a subset of functionality with “manual” behavior overrides whereas
- a mock generally sets expectations and verifies that certain methods were called

## HttpClient HttpTestingController

Now that we have this background in mind, let’s go back to writing our service test code.

Interacting with the live Spotify service every time we run our tests is a poor idea but thankfully Angular provides us with a way to create fake HTTP calls with HttpTestingController.

This class can be injected into a HttpClient instance and gives us control of how we want the HTTP interaction to act. We can interfere and assert in a variety of different ways: we can manually set a response, simulate an HTTP error, and add expectations, like asserting the URL being requested matches what we want, if the provided request parameters are correct and a lot more.

So the idea here is that we’re going to provide our code with a “fake” HttpClient library. This “fake” library will appear to our code to be the real HttpClient library: all of the methods will match, it will return responses and so on. However, we’re not actually going to make the requests.

In fact, beyond not making the requests, our HttpTestingController will actually allow us to setup expectations and watch for behaviors we expect.

## TestBed.configureTestingModule and Providers

When we test our Angular apps we need to make sure we configure the top-level NgModule that we will use for this test. When we do this, we can configure providers, declare components, and import other modules: just like you would when using NgModules generally.

Sometimes when testing Angular code, we manually setup injections. This is good because it gives us more control over what we're actually testing.

So in the case of testing HttpClient requests, we don't want to inject the "real" HttpClient class, but instead we want to inject something that looks like HttpClient, but really intercepts the requests and returns the responses we configure.

To do that, we create a version of the HttpClient class that uses HttpTestingController internally.

To do this, we use the TestBed.configureTestingModule in the beforeEach hook. This hook takes a callback function that will be called before each test is run, giving us a great opportunity to configure alternative class implementations.

```
code/routes/music/src/app/spotify.service.spec.ts
16 describe("SpotifyService", () => {
17   beforeEach(() => {
18     TestBed.configureTestingModule({
19       imports: [HttpClientTestingModule],
20       providers: [SpotifyService]
21     });
22   });
```

Notice that TestBed.configureTestingModule accepts an array of providers in the providers key to be used by the test injector.

## Testing getTrack

Now, when writing tests for the service, we want to verify that we're calling the correct URL.

If you haven't looked at the Routing chapter music example in a while, you can find the code for this example here
