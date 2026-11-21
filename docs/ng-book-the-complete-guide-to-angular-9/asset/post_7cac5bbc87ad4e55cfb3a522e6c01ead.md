
```
code/http/src/app/you-tube-search/you-tube-search.component.before.spec.ts

66 req.flush({
67 items: [
68 {
69 id: { videoId: 'VIDEO_ID' },
70 snippet: {
71 title: 'TITLE',
72 description: 'DESCRIPTION',
73 thumbnails: {
74 high: { url: 'THUMBNAIL_URL' }
75 }
76 }
77 ]
78 }
79 });
```

If you noticed before, we're using fakeAsync that requires us to manually sync asynchronous code by calling tick(). When we do that here, we expect that the search finished executing and our res variable to have a value.

Now is the time to evaluate that value:

```
code/http/src/app/you-tube-search/you-tube-search.component.before.spec.ts

83 const video = res[0];
84 expect(video.id).toEqual({ 'VIDEO_ID' });
85 expect(video.title).toEqual('TITLE');
86 expect(video.description).toEqual('DESCRIPTION');
87 expect(video.thumbnailUrl).toEqual('THUMBNAIL_URL');
```

We are getting the first element from the list of responses. We know it's a SearchResult, so we're now checking that each attribute was set correctly, based on our provided response: the id, title, description and thumbnail URL should all match.

With this, we completed our first goal when writing this test. However, didn't we just say that having a huge it method and having too many expects are testing code smells?

We did, so before we continue let's refactor this code to make isolated assertions easier.

Add the following helper function inside our describe('search', ...):

```
code/http/src/app/you-tube-search/you-tube-search.component.spec.ts

81 function search(term: string, response: any, callback) {
82   return inject(
83     [YouTubeSearchService, HttpTestingController],
84     fakeAsync((service, httpMock) => {
85       let res;
86
87       // search
88       service.search(term).subscribe(_res => {
89         res = _res;
90       });
91
92       const req = httpMock.expectOne({ method: 'GET' });
93       req.flush(response);
94       tick();
95
96       callback(req.request, res);
97     })
98   );
99 }
```

Let's see what this function does: it uses inject and fakeAsync to perform the same thing we were doing before, but in a configurable way. We take a search term, a response and a callback function. We use those parameters to call the search method with the search term, set the fake response and call the callback function after the request is finished, providing the request and the response objects.

This way, all our test need to do is call the function and check one of the objects.

Let's break the test we had before into four tests, each testing one specific aspect of the response:

```
code/http/src/app/you-tube-search/you-tube-search.component.spec.ts

101 it(
102 'parses YouTube video id',
103 search('hey', defaultResponse, (req, res) => {
104 const video = res[0];
105 expect(video.id).toEqual('VIDEO_ID');
106 });
107 });
108
109 it(
110 'parses YouTube video title',
111 search('hey', defaultResponse, (req, res) => {
112 const video = res[0];
113 expect(video.title).toEqual('TITLE');
114 });
115 });
116
117 it(
118 'parses YouTube video description',
119 search('hey', defaultResponse, (req, res) => {
120 const video = res[0];
121 expect(video.description).toEqual('DESCRIPTION');
122 });
123 });
124
125 it(
126 'parses YouTube video thumbnail',
127 search('hey', defaultResponse, (req, res) => {
128 const video = res[0];
129 expect(video.description).toEqual('DESCRIPTION');
130 });
131 });
```

Doesn't it look good? Small, focused tests that test only one thing. Great!

Now it should be really easy to add tests for the remaining goals we had:

### code/http/src/app/you-tube-search/you-tube-search.component.spec.ts

```
it(
  'sends the query',
  search('term', defaultResponse, (req, res) => {
    expect(req.url).toContain('q=term');
  });
});

it(
  'sends the API key',
  search('term', defaultResponse, (req, res) => {
    expect(req.url).toContain('key=YOUTUBE_API_KEY');
  });
});

it(
  'uses the provided YouTube URL',
  search('term', defaultResponse, (req, res) => {
    expect(req.url).toMatch(/^YOUTUBE_API_URL\//);
  });
});
```

Feel free to add more tests as you see fit. For example, you could add a test for when you have more than one item on the response, with different attributes. See if you can find other aspects of the code you'd like to test.

## Conclusion

The Angular team has done a great job building testing right into Angular. It's easy to test all of the aspects of our application: from controllers, to services, forms and HTTP. Even testing asynchronous code that was a difficult to test is now a breeze.

## Converting an AngularJS 1.x App to Angular

If you've been using Angular for a while, then you probably already have production AngularJS 1 apps. Angular is great, but there's no way we can drop everything and rewrite our entire production apps in Angular. What we need is a way to incrementally upgrade our AngularJS 1 app. Thankfully, Angular has a fantastic way to do that.

The interoperability of AngularJS 1 (ng1) and Angular (ng2) works really well. In this chapter, we're going to talk about how to upgrade your ng1 app to ng2 by writing a hybrid app. A hybrid app is running ng1 and ng2 simultaneously (and we can exchange data between them).

### Peripheral Concepts

When we talk about interoperability between AngularJS 1 and Angular, there's a lot of peripheral concepts. For instance:

**Mapping AngularJS 1 Concepts to Angular:** At a high level, ng2 Components are ng1 directives. We also use Services in both. However, this chapter is about using both ng1 and ng2, so we're going to assume you have basic knowledge of both. If you haven't used ng2 much, checkout the chapter on How Angular Works before reading this chapter.

**Preparing ng1 apps for ng2:** AngularJS 1.5 provides a new .component method to make “component-directives”. .component is a great way to start preparing your ng1 app for ng2. Furthermore, creating thin controllers (or banning them altogether⁴⁰) is a great way to refactor your ng1 app such that it's easier to integrate with ng2.

Another way to prepare your ng1 app is to reduce or eliminate your use of two-way data-binding in favor of a one-way data flow. In-part, you'd do this by reducing

40 http://teropa.info/blog/2014/10/24/how-ive-improved-my-angular-apps-by-banning-ng-controller.html

$scope changes that pass data between directives and instead use services to pass your data around.

These ideas are important and warrant further exploration. However, we’re not going to extensively cover best-practices for pre-upgrade refactoring in this chapter.

Instead, here’s what we are going to talk about:

**Writing hybrid ng1/ng2 apps**: ng2 provides a way to bootstrap your ng1 app and then write ng2 components and services. You can write ng2 components that will mix with ng1 components and it “just works”. Furthermore, the dependency injection system supports passing between ng1 and ng2 (both directions), so you can write services which will run in either ng1 or ng2.

The best part? Change detection runs within Zones, so you don’t need to call $scope.apply() or worry much about change-detection at all.

### What We're Building

In this chapter, we’re going to be converting an app called “Interest” - it’s a Pinterest-like clone. The idea is that you can save a “Pin” which is a link with an image. The Pins will be shown in a list and you can “fav” (or unfav) a pin.

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_658_0.png)

Our completed Pinterest-like app

You can find the completed code for both the ng1 version and the completed hybrid version in the sample code download under code/upgrade/ng1 and code/conversion/hybrid

The hybrid app is written using Angular CLI. In order to run it, change into the directory and type:

```
1: npm install
2: npm start
```

Before we dive in, let's set the stage for interoperability between ng1 and ng2

### Mapping AngularJS 1 to Angular

From a high level, the five main parts of AngularJS 1 are:

- Directives
- Controllers
- Scopes
- Services
- Dependency Injection

Angular changes this list significantly. You might have heard that at ngEurope 2014 Igor and Tobias from the Angular core team announced that they were killing off several ‘core’ ideas in AngularJS 1 (video here(14)). Specifically, they announced that Angular was killing off:

- $scope (& two-way binding by default)
- Directive Definition Objects
- Controllers
- angular.module

(14)https://www.youtube.com/watch?v=gNmWybAyBHI
