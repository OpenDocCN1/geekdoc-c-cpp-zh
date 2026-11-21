```
```javascript
#!/usr/bin/env node

const
port = (process.env.PORT || process.env.PORT || 3000),
http = require('http');

http.createServer((req, res) => {
    const msg = url.parse(req.url, true).query.msg.replace(/[^a-zA-Z ]/g, "").replace(/[^a-zA-Z ]/g, "").trim() || "world";
    res.statusCode = 200;
    res.setHeader('Content-Type', 'text/html');
    res.end(`<h1>${capitalize(msg)}</h1>`);
}).listen(port);

console.log('Server running at http://localhost:${port}/');

// Capitalize the first letter of all words
function capitalize(str) {
    return str
    .split(' ')
    .map((word) =>
    word.charAt(0).toUpperCase() + word.slice(1))
    .join(' ');
}
```
```

Click any line number to set a breakpoint denoted by a blue marker. A **breakpoint** specifies where the debugger should pause processing so you can