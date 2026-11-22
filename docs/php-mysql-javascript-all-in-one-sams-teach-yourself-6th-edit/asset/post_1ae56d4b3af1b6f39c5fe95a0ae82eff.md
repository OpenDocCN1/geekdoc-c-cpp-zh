
When the post() jQuery method is used, the syntax is essentially the same:

```
$.post("serverScript.php",
   {param1: "value1", param2: "value2"},
   function(data) {
      alert("Server responded: " + data);
   }
);
```

# Summary

In this chapter, you learned how AJAX, or remote scripting, enables JavaScript to communicate with a web server and retrieve results in a seemingly uninterrupted way for the user. You created a reusable AJAX library that can be used to create any number of AJAX applications, and you created a sample quiz using questions and answers stored in an XML file. Finally, you created a live search form using AJAX and PHP and then learned you could perform similar functions using jQuery's built-in AJAX functionality.

# Q&A

Q. What happens if the server is slow, or never responds to the request?

A. When your server is slow, the callback function is called late or not at all. This can cause trouble with overlapping requests: For example, in the live search example, an erratic server might cause the responses for the first few characters typed to come in a few seconds apart, thus confusing the user. You can remedy this problem by checking the readyState property to make sure that a request is not already in progress before you start another one.

Q. In the live search example, why is the onkeydown event handler necessary? Wouldn't the onchange event be easier to use?

A. Although onchange tells you when a form field has changed, it is not triggered until the user moves on to a different field—it doesn't work for “live” search, so you have to watch for key presses instead. The onkeypress handler would work; however, in some browsers it doesn't detect the Backspace key, and it's nice to have the search update when you backspace to shorten the query.

# Workshop

The Workshop contains quiz questions and exercises to help you solidify your understanding of the material covered. Test your knowledge of AJAX by answering the following questions. Try to answer all questions before looking at the “Answers” section that follows.

# Quiz

- 1. Which of the following is the A in AJAX?
  - A. Advanced
  - B. Asynchronous
  - C. Application

- 2. Which property of an XMLHttpRequest object indicates whether the request was successful?
  - A. status
  - B. readyState
  - C. success

- 3. True or false? jQuery has numerous AJAX-related functions that you could use instead of creating your own.

# Answers

- 1. B. AJAX stands for Asynchronous JavaScript and XML.
- 2. A. The status property indicates whether the request was successful; readyState indicates whether the request is complete, but it does not indicate success.
- 3. True, but it comes at the cost of loading additional information in the user's browser.

# Exercises

- If you want to gain more experience with AJAX, try the following exercises:
  - Build your own XML file of questions and answers on your favorite topic and try it with the quiz example.
  - Use the AJAX library to add an AJAX feature to your site or create a simple example of your own.
  - Rewrite the quiz example using one or more of jQuery's built-in AJAX functions.

This page intentionally left blank

# CHAPTER 12: PHP Fundamentals: Variables, Strings, and Arrays

## What You'll Learn This Chapter:

- All about variables—what they are, why you need to use them, and how to use them
- Understanding and using data types
- How to use some of the more commonly used operators
- How to use operators to create expressions
- How to define and use constants
- How to create associative and multidimensional arrays
- How to use the numerous array-related functions built in to PHP

In this chapter, you get your hands dirty with some of the nuts and bolts of the PHP scripting language, including variables, strings, operators, and arrays. It might sound like a lot, but even if this is your first foray into PHP, don't worry—the earlier chapters on JavaScript fundamentals have prepared you for this one. No matter that JavaScript is on the client side and PHP is on the server side, these languages contain similar concepts and structures.

Even if you're fully familiar with these concepts as used in JavaScript, this chapter covers a few PHP-specific features with regard to global variables, data types, and changing types. Similarly, the functions discussed that enable you to create, modify, and manipulate arrays are specific to PHP.

## Variables

Just as in JavaScript, a variable in PHP is a special container that you can define, which then “holds” a value, such as a number, string, object, array, or a Boolean. Variables are fundamental to all kinds of programming languages. Without variables, you would be forced to hard-code each specific value used in your scripts. With variables, you can create templates for operations, such as adding two numbers, without worrying about the specific values the variables represent. Values are given to the variables when the script is run, possibly through user input, through a database query, or from the result of another action earlier in the script. In other words, variables should be used whenever the data in your script is liable to change—either during the lifetime of the script or when it is passed to another script for later use.

In PHP, a variable consists of a name of your choosing, preceded by a dollar sign ($). Variable names can include letters, numbers, and the underscore character (_), but they cannot include spaces. Names must begin with a letter or an underscore. The following list shows some legal variables:

- $a
- $a_longish_variable_name
- $_24563
- $leepyZZZ

### NOTE

Your variable names should be meaningful as well as consistent in style. For example, if your script deals with name and password values, do not create a variable called $n for the name and $p for the password—those are not meaningful names for anyone other than you, at that particular moment. If you pick up that script weeks later, you might think that $n is the variable for number rather than name and that $p stands for page rather than password. And what if a co-worker has to modify your script? How will that person know what $n and $p stand for? You can use whatever naming convention you want for variables in your scripts, as long as the names are descriptive and follow some sort of pattern that others can understand.

A semicolon (;), also known as the instruction terminator, is used to end a PHP statement. The semicolons in the next fragments of code are not part of the variable names but are used to end the statement that declares the variable as “alive and kicking,” if you will. To declare a variable, you need only include it in your script. When you declare a variable, you usually assign a value to it in the same statement, as shown here:

```
$num1 = 8;
$num2 = 23;
```

The preceding lines declare two variables and use the assignment operator (=) to assign values to them. You will learn about assignment in more detail in the “Using Expressions and Operators” section later in this chapter. After you assign values to your variables, you can treat them exactly as if they were the values themselves. In other words,

```
echo $num1;
```

is equivalent to

```
echo 8;
```

as long as $num1 is assigned a value of 8.

## Global Variables

In addition to the rules for naming variables in PHP, there are rules regarding the availability of variables. In general, the assigned value of a variable is present only within the function or script where it resides. For example, if you have `scriptA.php` that holds a variable called `$name` with a value of `joe`, and you want to create `scriptB.php` that also uses a `$name` variable, you can assign to that second `$name` variable a value of `jane` without affecting the variable in `scriptA.php`. The value of the `$name` variable is local to each script, and the assigned values are independent of each other.

However, you can also define the `$name` variable as `global` within a script or function. If the `$name` variable is defined as a global variable in both `scriptA.php` and `scriptB.php`, and these scripts are connected to each other (that is, one script calls the other or includes the other), there will be just one value for the now-shared `$name` variable. Examples of global variable scope are explained in more detail in Chapter 13, “PHP Fundamentals: Functions, Objects, and Flow Control.”

## Superglobal Variables

In addition to global variables of your own creation, PHP has several predefined variables called `superglobals`. These variables are always present, and their values are available to all your scripts. Each of the following superglobals is actually an array of other variables:

- `$_GET` contains any variables provided to a script through the `GET` method.
- `$_POST` contains any variables provided to a script through the `POST` method.
- `$_COOKIE` contains any variables provided to a script through a cookie.
- `$_FILES` contains any variables provided to a script through file uploads.
- `$_SERVER` contains information such as headers, file paths, and script locations.
- `$_ENV` contains any variables provided to a script as part of the server environment.
- `$_REQUEST` contains any variables provided to a script via `GET`, `POST`, or `COOKIE` input mechanisms.
- `$_SESSION` contains any variables that are currently registered in a session.

The examples in this book use superglobals in all applicable situations. Using superglobals is crucial in creating secure applications because, in part, they reduce the likelihood of user-injected input to your scripts. By coding your scripts to accept only what you want, in a manner defined by you (from a form using the `POST` method or from a session, for example), you can eliminate some of the problems created by loosely written scripts.
