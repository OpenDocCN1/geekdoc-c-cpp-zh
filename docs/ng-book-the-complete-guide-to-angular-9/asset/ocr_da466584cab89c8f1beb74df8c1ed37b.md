```
code/http/src/app/you-tube-search/search-box.component.ts

22 @Component({
23   selector: 'app-search-box',
24   template: `
25     <input type="text" class="form-control" placeholder="Search" autofocus>
26   `,
27 })
28 
29 export class SearchBoxComponent implements OnInit {
30   @Output() loading: EventEmitter<boolean> = new EventEmitter<boolean>();
31   @Output() results: EventEmitter<SearchResult[]> = new EventEmitter<SearchResult[]>(){};
32 
33   constructor(private youtube: YouTubeSearchService,
34     private el: ElementRef) {
35   }
36 }
```

The selector we've seen many times before: this allows us to create a <app-search-box> tag.

The two @Outputs specify that events will be emitted from this component. That is, we can use the (output)="callback()" syntax in our view to listen to events on this component. For example, here's how we will use the app-search-box tag in our view later on:

```
<app-search-box
  (loading)="loading = $event"
  (results)="updateResults($event)"
></app-search-box>
```

In this example, when the SearchBoxComponent emits a loading event, we will set the variable loading in the parent context. Likewise, when the SearchBoxComponent emits a results event, we will call the updateResults() function, with the value, in the parent's context.

In the @Component class we're specifying the properties of the events with the names loading and results. In this example, each event will have a corresponding EventEmitter as an instance variable of the controller class. We'll implement that in a few minutes.

For now, remember that @Component is like the public API for our component, so here we're just specifying the name of the events, and we'll worry about implementing the EventEmitters later.