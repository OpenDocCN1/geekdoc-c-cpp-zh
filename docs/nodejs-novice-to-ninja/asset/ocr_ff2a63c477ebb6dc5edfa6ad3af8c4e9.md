# # Chapter 5: Getting Started with Express

In this chapter, you’ll create a web server application that constructs and returns simple web pages. It will help you become more familiar with:

+   - npm (Node Package Manager)
+   - ES6 modules
+   - the Express framework
+   - URL routing
+   - HTML template engines

# ## Why use Express?

You created a small web server application in Chapter 3. It’s fast, and it works well, but a complex web application requires features such as URL routing, query string parsing, posted data decoding, HTML templates, image serving, and more. You could write this yourself, but much of that effort is already implemented in Express.

Express is a Node.js web server framework that promotes itself as “fast, unopinionated, and minimalist”. It allows you to concentrate on your application’s business logic without having to worry too much about web server technicalities such as URL routing, parsing data, setting HTTP headers, and so on.

Various web server frameworks are available in the Node.js ecosystem, including Fastify, Koa, and Hapi. These may be more recent, more regularly maintained, faster, and a better fit for your application. However, Express was one of the first web frameworks and influenced all that followed. It’s stable, easy to use, and remains popular, with 18 million downloads per week. You’re more likely to encounter Express than another framework.