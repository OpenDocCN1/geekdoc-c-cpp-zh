```
// page hit count middleware
app.use(async (req, res, next) => {
  try {
    req.count = await pagehit(req);
    if (req.count) {
      next();
    } else {
      res.status(400).send('No referrer');
    }
  } catch(err) {
    res.status(503).send('Pagehit service down');
  }
});
```

A single /hit.svg route is defined, which returns an SVG image containing the req.count value:

```
// SVG counter response
app.get('/hit.svg', (req, res) => {
  res
    .set('Content-Type', 'image/svg+xml')
    .send(`<svg xmlns="http://www.w3.org/2000/svg" width="${
String(req.count) }.
<!-- length * 0.6 --><height="1em"><text x="50%" y="75%" font-
family="sans-serif" font-size="1em" text-anchor="middle" dominant-
baseline="middle">${ req.count }</text></svg>`);
});
```

The response ends once the SVG is returned to the calling browser.

# Stop the MongoDB Application

Stop both the Node.js page hit application and test page server by pressing ctrl|Cmd + c in their terminals. From the same project directory, stop the MongoDB database and Adminer client with docker-compose down.