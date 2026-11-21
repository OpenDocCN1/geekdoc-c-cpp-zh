On the button we bind to (click) to call the makeRequest function in our controller, which we'll define in a minute.

We want to indicate to the user that our request is loading, so to do that we will show loading... if the instance variable loading is true, using ngIf.

The data is an object. A great way to debug objects is to use the json pipe as we do here. We've put this in a pre tag to give us nice, easy to read formatting.

# Building the SimpleHttpComponent Controller

We start by defining a new class for our SimpleHttpComponent:

```
code/http/src/app/simple-http/simple-http-component.ts
export class SimpleHttpComponent implements OnInit {
  data: Object;
  loading: boolean;
}
```

We have two instance variables: data and loading. This will be used for our API return value and loading indicator respectively.

Next we define our constructor:

```
code/http/src/app/simple-http/simple-http-component.ts
constructor(private http: HttpClient) {}
```

The constructor body is empty, but we inject one key module: HttpClient.

> Remember that when we use the public keyword in public http: HttpClient TypeScript will assign http to this.http. It's a shorthand for:
> // other instance variables here
> http: HttpClient;
> constructor(http: HttpClient) {
>   this.http = http;
> }

Now let's make our first HTTP request by implementing the makeRequest function: