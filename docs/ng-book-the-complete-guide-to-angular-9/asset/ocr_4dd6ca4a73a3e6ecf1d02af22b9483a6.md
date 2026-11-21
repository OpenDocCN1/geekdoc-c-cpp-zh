```
code/routes/music/src/app/search/search.component.html

38   <a [routerLink]="['/albums', t.album.id]">
39       {{ t.album.name }}
40   </a>
41
</h4>
```

# SearchComponent Class

Let's take a look at the constructor first:

```
code/routes/music/src/app/search/search.component.ts

22 export class SearchComponent implements OnInit {
23   query: string;
24   results: Object;
25
26   constructor(private spotify: SpotifyService,
27     private router: Router,
28     private route: ActivatedRoute) {
29     this.route
30     .queryParams
31     .subscribe(params => { this.query = params['query'] || ''; });
32   }
```

Here we're declaring two properties:

+   * query for current search term and
+   * results for the search results

On the constructor we're injecting the SpotifyService (that we created above), Router, and the ActivatedRoute and making them properties of our class.

In our constructor we subscribe to the queryParams property - this lets us access query parameters, such as the search term (params['query']).

In a URL like: http://localhost/#/search?query=cats&order=ascending, queryParams gives us the parameters in an object. This means we could access the order with params['order'] (in this case, ascending).

Also note that queryParams are different than route.params. Whereas route.params match parameters in the route queryParams match parameters in the query string.

In this case, if there is no query param, we set this.query to the empty string.