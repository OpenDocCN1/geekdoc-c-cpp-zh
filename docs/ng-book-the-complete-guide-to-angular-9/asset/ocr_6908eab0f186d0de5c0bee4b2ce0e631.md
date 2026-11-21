Here instead of redirecting (like we do in the real router config) for the empty URL, we're just using BlankCmp.

Of course, if you want to use the same RouterConfig as in your top-level app then all you need to do is export it somewhere and import it here.

If you have a more complex scenario where you need to test lots of different route configurations, you could even accept a parameter to the musicTestProviders function where you use a new router configuration each time.

There are many possibilities here and you'll need to pick whichever fits best for your team. This configuration works for cases where your routes are relatively static and one configuration works for all of the tests.

Now that we have all of the dependencies, we create the new Router and call r.initialNavigation() on it.

# ActivatedRoute

The ActivatedRoute service keeps track of the “current route”. It requires the Router itself as a dependency so we put it in deps and inject it.

# MockSpotifyService

Earlier we tested our SpotifyService by mocking out the HTTP library that backed it. Instead here, we’re going to mock out the whole service itself. Let’s look at how we can mock this out, or any, service.

# Mocking dependencies

If you look inside music/test you’ll find a mocks/spotify.ts file. Let’s take a look: