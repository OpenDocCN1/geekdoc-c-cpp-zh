# code/routes/music/src/app/test.test.module.ts

```
export function configureMusicTests() {
  const mockSpotifyService: MockSpotifyService = new MockSpotifyService();

TestBed.configureTestingModule({
  imports: [
    // // TODO RouterTestingModule.withRoutes coming soon
    RouterTestingModule,
    providers: [provideRoutes(routerConfig)]
  },
  TestModule
],
  providers: [
    mockSpotifyService.getProviders(),
    {
      provide: ActivatedRoute,
      useFactory: (r: Router) => r.routerState.root, deps: [ Router ]
    }
  ]
});
}
```

We start by creating an instance of MockSpotifyService that we will use to mock the real implementation of SpotifyService.

Next we use a class called TestBed and call configureTestingModule. TestBed is a helper library that ships with Angular to help make testing easier.

In this case, TestBed.configureTestingModule is used to configure the NgModule used for testing. You can see that we provide an NgModule configuration as the argument which has:

+   - imports and
+   - providers

In our imports we're importing

+   - The RouterTestingModule and configuring it with our routerConfig - this configures the routes for testing