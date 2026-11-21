```
res.render('home', {
 title: cfg.title,
 questions: await questionCount(),
 questionsMax: cfg.questionsMax,
 imported: req.query?.imported || null
 });

 });
```

This count and questionsMax is passed to an HTML view at web/views/home.ejs. It shows a link to the home page with an /?import query string when further questions can be loaded:

```
<% if (questions < questionsMax) { %>
<p><a href="/?import">Import questions&hellip;</a></p>
<% } %>
```

When clicked, it reloads the home page with an ?import query string, which triggers the if block above. This executes questionsImport() in web/lib/questionsimport.js and returns the number of questions imported.

The code then redirects back to the home page with an ?imported=N query string, which shows the number of imported questions. Assuming there's at least one question in the database, the web/views/home.ejs view displays the START and JOIN game options:

```
<% if (questions) { %>
<section class="tabs">
<article id="new">
<h2>START A NEW GAME</h2>
<!--- more code -->
<% } %>
```

# Why Does the Number of Imported Questions Vary?

The Open Trivia Database API returns a random set of questions. Some may