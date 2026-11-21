```
res.statusCode = 200;
res.setHeader('Content-Type', 'text/html');
res.end(`<p>Hello ${ nameArg }!</p>`);
}).listen(port);

console.log(`Server running at http://localhost:${ port }/`);

// capitalize the first letter of all words
function capitalize(str) {
    return str
    .trim()
    .toLowerCase()
    .split(' ')
    .map(word => word.charAt(0).toUpperCase() + word.slice(1))
    .join(' ');
}
```

Now open http://localhost:3000/from/Node.js in your browser. Chances are that you'll see “Hello World!”, because your previous application instance is still running!

Switch to the terminal and press Ctrl | Cmd + C to stop the application. Restart it with node webhello.js, return to your browser, and refresh the page to see “Hello From Node.js!”