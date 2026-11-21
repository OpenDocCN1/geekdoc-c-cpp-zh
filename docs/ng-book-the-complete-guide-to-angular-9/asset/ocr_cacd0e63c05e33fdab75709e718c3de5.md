```
}
}
```

and the template:

```
<div class="container">
  <div class="page-header">
    <h1>YouTube Search</h1>
    <img
      style="float: right;"
      *ngIf="loading"
      src="assets/images/loading.gif" />
  </h1>
  </div>

  <div class="row">
    <div class="input-group input-group-lg col-md-12">
      <app-search-box
        (loading)="$event"
        (results)="updateResults($event)">
      </app-search-box>
    </div>
  </div>

  <div class="row">
    <app-search-result
      *ngFor="let result of results"
      [result]="result">
    </app-search-result>
  </div>
</div>
```

There we have it! A functional search-as-you-type implemented for YouTube video search! Try running it from the code examples if you haven't already.

# @angular/common/http API

Of course, all of the HTTP requests we've made so far have simply been GET requests. It's important that we know how we can make other requests too.