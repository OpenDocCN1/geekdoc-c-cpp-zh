# code/http/src/app/you-tube-search/you-tube-search.component.spec.ts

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

# Conclusion

The Angular team has done a great job building testing right into Angular. It's easy to test all of the aspects of our application: from controllers, to services, forms and HTTP. Even testing asynchronous code that was a difficult to test is now a breeze.