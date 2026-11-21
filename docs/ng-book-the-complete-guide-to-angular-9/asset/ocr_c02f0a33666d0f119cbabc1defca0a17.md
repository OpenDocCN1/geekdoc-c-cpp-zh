```
code/routes/routing/src/index.html

<!doctype html>
<html>
<head>
  <meta charset="utf-8">
  <title>Routing</title>
  <base href="/">

  <meta name="viewport" content="width=device-width, initial-scale=1">
  <link rel="icon" type="image/x-icon" href="favicon.ico">
</head>
<body>
  <app-root>Loading ...</app-root>
</body>
</html>
```

The code should be familiar by now, with the exception of this line:

```
<base href="/">
```

This line declares the base HTML tag. This tag is traditionally used to tell the browser where to look for images and other resources declared using relative paths.

It turns out Angular Router also relies on this tag to determine how to construct its routing information.

For instance, if we have a route with a path of /hello and our base element declares href="/app", the application will use /app/* as the concrete path.

Sometimes though, coders of an Angular application don't have access to the head section of the application HTML. This is true for instance, when reusing headers and footers of a larger, pre-existing application.

Fortunately there is a workaround for this case. You can declare the application base path programmatically, when configuring our NgModule by using the APP_BASE_HREF provider: