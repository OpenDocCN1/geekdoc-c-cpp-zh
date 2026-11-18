# # A Basic HTML5 Template

As you learn HTML5 and add new techniques to your toolbox, you're likely to want to build yourself a boilerplate, from which you can begin all your HTML5-based projects. We encourage this, and you may also consider using one of the many online sources that provide a basic HTML5 starting point for you. 2

In this project, however, we want to build our code from scratch and explain each piece as we go along. Of course, it would be impossible for even the most fantastical and unwieldy sample site we could dream up to include _every_ new element or technique, so we'll also explain many new features that don't fit into the project. This way, you'll be familiar with a wide set of options when deciding how to build your HTML5 and CSS3 websites and applications, enabling you to use this book as a quick reference for a number of features and techniques.

Let's start simple, with a bare-bones HTML5 page:

```
<!DOCTYPE html>
<html lang="en">
<head>
	<meta charset="utf-8">
	<title>The HTML5 Herald</title>
	<meta name="description" content="The HTML5 Herald">
	<meta name="author" content="SitePoint">
	<link rel="stylesheet" href="css/styles.css">
	<!--[if lt IE 9]>
	<script src="js/html5shim.js"></script><![endif]-->
</head>
<body>
	<script src="js/scripts.js"></script>
```

2 A few you might want to look into can be found at html5boilerplate.com [https://html5boilerplate.com/] and https://github.com/murtaugh/HTML5.Reset.