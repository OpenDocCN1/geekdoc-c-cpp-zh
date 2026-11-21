# code/upgrade/ng1/index.html

```
<!DOCTYPE html>
<html ng-app="interestApp">
<head>
<meta charset="utf-8">
<title>Interest</title>
<link rel="stylesheet" href="css/bootstrap.min.css">
<link rel="stylesheet" href="css/sf.css">
<link rel="stylesheet" href="css/interest.css">
</head>
<body class="container-fullwidth">
<div class="page-header">
<div class="container">
<h1>Interest <small>what you're interested in</small></h1>
<div class="navLinks">
<a ui-sref="home" id="navLinkHome">Home</a>
<a ui-sref="add" id="navLinkAdd">Add</a>
</div>
</div>
</div>
<div id="content">
<div ui-view=""></div>
</div>
<script src="js/vendor/lodash.js"></script>
<script src="js/vendor/angular.js"></script>
<script src="js/vendor/angular-ui-router.js"></script>
<script src="js/app.js"></script>
</body>
</html>
```

# Looking at the code above:

+   - Notice that we're using ng-app in the html tag to specify that this app uses the module interestApp.
+   - We load our javascript with script tags at the bottom of the body.
+   - The template contains a page-header which stores our navigation
+   - We're using ui-router which means we:
+     - Use ui-sref for our links (Home and Add) and
+     - We use ui-view where we want the router to populate our content.