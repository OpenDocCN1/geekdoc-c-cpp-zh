To improve web application performance, you should compress assets before they're returned to the browser over the network. The compression middleware module can handle this for you. Stop your app, then install the module:

```
npm install compression
```

The dependencies section of your package.json file updates accordingly:

```
"dependencies": {
  "compression": "^1.7.4",
  "express": "^4.17.1"
}
```

Load the module at the top of index.js:

```
// Express application
import express from 'express';
import compression from 'compression';
```

Then add it as one of the first middleware functions (before routers and static file handlers):

```
// HTTP compression
app.use( compression() );
```

It won't make a noticeable difference to performance here, but addressing performance at the start of a project puts you one step ahead of most teams!

# ## Disable Express Identification

By default, Express sets the following HTTP response header:

```
X-Powered-By: Express
```

It doesn't do any harm, but you can disable it with app.disable() in index.js:

```
// Express initiation
const app = express();
```