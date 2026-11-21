```
const req = httpMock.expectOne({ method: 'GET' });
req.flush({
  items: [
    {
      id: { videoId: 'VIDEO_ID' },
      snippet: {
        title: 'TITLE',
        description: 'DESCRIPTION',
        thumbnails: {
          high: { url: 'THUMBNAIL_URL' }
        }
      }
    }
  ]
});
tick();

const video = res[0];
expect(video.id).toEqual('VIDEO_ID');
expect(video.title).toEqual('TITLE');
expect(video.description).toEqual('DESCRIPTION');
expect(video.thumbnailUrl).toEqual('THUMBNAIL_URL');

httpMock.verify();
});
});
});
]);
```

Here we're calling the method we're testing: search. We're calling it with the term hey and capturing the response on the res variable.

Here we are telling HttpClient to return a fake response that will match the relevant fields what we expect the YouTube API to respond when we call the real URL. We do that by using the req.flush method of the connection.