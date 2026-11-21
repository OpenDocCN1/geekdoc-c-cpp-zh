```
code/http/src/app/more-http-requests/more-http-requests.component.ts

makePost(): void {
    this.loading = true;
    this.http
      .post(
        'https://jsonplaceholder.typicode.com/posts',
        JSON.stringify({
          body: 'bar',
          title: 'foo',
          userid: 1
        })
      )
      .subscribe(data => {
        this.data = data;
        this.loading = false;
      });
}
```

When writing our test for this method, our goal is to test two things:

+   1. the request method (POST) is correct and that
+   2. the URL we're hitting is also correct.

Here's how we turn that into a test:

First, we'll need to setup our tests to use the HttpClientTestingModule and HttpTestingController:

```
code/src/app/more-http-requests/more-http-requests.component.spec.ts

import {
  async,
  inject,
  ComponentFixture,
  TestBed
} from '@angular/core/testing';

import { HttpClient, HttpRequest, HttpHeaders } from "@angular/common/http";
import {
  HttpTestingController,
  HttpClientTestingModule
```