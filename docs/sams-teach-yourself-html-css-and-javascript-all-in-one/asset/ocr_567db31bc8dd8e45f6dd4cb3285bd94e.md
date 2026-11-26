# LISTING 17.2 Continued

```
alert("Greetings, " + who);
}
</script>
</head>
<body>
<h1>Function Example</h1>
<script type="text/javascript">
//Prepare to be greeted twice.</p>
Greet("Fred");
Greet("Ethel");
</script>
</body>
</html>
```

This listing includes a second set of <script> tags in the body of the page. The second script includes two function calls to the Greet function, each with a different name.

Now that you have a script that actually does something, try loading it into a browser. You should see something like Figure 17.1, which shows the Greeting script when it is initially loaded in a browser.

FIGURE 17.1 The output of the Greeting example.

![](bbox=[0.303, 0.523, 0.725, 0.85])

> NOTE Notice that the second alert message isn't displayed until you press the OK button on the first alert. This is because JavaScript processing is halted while alerts are displayed.