![](bbox=[0.115, 0.092, 0.842, 0.545])

Experiment with different URL paths and analyze the nameArg declaration to understand how it works.

Switch back to the Node.js terminal after you've tried a few URLs. It's logging each request, and you'll see something like this:

```
$ node webhello.js
Server running at http://localhost:3000/
/from/Node.js
/favicon.ico
/craig
/favicon.ico
```

What are those unexpected /favicon.ico requests? You'll investigate further and debug in the next chapter.