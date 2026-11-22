
```
print $myCritter->getName();
?>
</body>
</html>
```

The one new feature of this program is how it includes the Critter class definition from another file. Since objects are meant to be re-used, it makes a lot of sense to put a class in its own file. Then any program that wants to use the class can simply import the php file containing the original class definition.

## Inheriting from a Parent Class

You've seen encapsulation and polymorphism. The third pillar of OOP is a concept called inheritance.

Inheritance is used to build on previous work and add new features to it. It is used to build common functionality and at the same time allow variation. In writing a game using Critters, for example, I define all the characteristics common to everything in the base Critter class and then add a bunch of subclasses for the various types. These subclasses incorporate additions or deviations from the basic behavior. Think again of the police car I mentioned earlier in this chapter. The car is a base class while a police car is an extension of the base class.

The Inherit.php program adds some new features to the basic Critter class:

```
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html lang="EN" dir="ltr" xmlns="http://www.w3.org/1999/xhtml">
<head>
<title>Glitter Critter</title>
</head>
<body>
<?php

// Incorporating Inheritance

//pull up the Critter class
include "critter.php";

//create new Glitter Critter based on Critter
class GlitterCritter extends Critter{
//add one method
function glow(){
print "<p>". $this->name . " gently shimmers...</p> \n";
} // end glow

//over-ride the setName method
function setName($newName){
$this->name = "Glittery " . $newName;
} // end setName

} // end GC class def

//make an instance of the new critter
$theCritter = new GlitterCritter("Gloria");

//GC has no constructor, so it 'borrows' from its parent

print "<p>Critter name: " . $theCritter->getName() . "</p> \n";

//invoke new glow method
$theCritter->glow();
?>
</body>
</html>
```

The program begins by including the previously designed Critter class. I could now make instances of that class, but I have something sneakier in mind. I want to make a new type of Critter that knows how to glow. I'll call it the GlitterCritter. (I also wrote prototypes for the BitterCritter, BitterCritter, and SpitterCritter, but I decided not to include them in the book.)

I defined the GlitterCritter just like any other class, except for the extends keyword:

```
class GlitterCritter extends Critter{
```

Unless I indicate otherwise, the GlitterCritter will act just like an ordinary Critter. It automatically inherits all properties, methods, and even the constructor from the parent class. The extends keyword indicates that the GlitterCritter is an extension or improvement of the Critter class. I added two methods to the class. One brand new method is called glow(). The original Critter class doesn't have a glow() method. The other method is called setName(). The original Critter class has a setName() method as well.
When you run the program, you see a page like Figure 7.10.

![](img/0491b556bd59d854a92ff3f00714cc3a_305_0.png)

**FIGURE 7.10**
The GlitterCritter
has some new
tricks and borrows
others from the
original Critter.

Since GlitterCritter is based on Critter and I'm making an instance of GlitterCritter, the default behavior of $theCritter is just like an ordinary Critter. GlitterCritter doesn't have
a constructor, so it uses the constructor from Critter. When I added the glow() method, the
GlitterCritter was able to do something its parent couldn't. When I created a new method
that had the same name as a method in the parent class, the new method overrode the original
method, changing the behavior. Note that I didn't change the constructor at all, but since the
constructor calls the addName() method, GlitterCritter names all begin with Glitter.

> ## IN THE REAL WORLD
> 
> Entire books have been written about OOP. This chapter means to whet your appetite
> for the power and flexibility this programming style offers. I encourage you to read
> more about OOP and to investigate languages that support the paradigm more completely than does PHP.

## BUILDING THE SUPERHTML CLASS

Now that you understand something about object-oriented methodology, you can look at the innards of the SuperHTML. Although the class has a lot of code, everything is made up of very simple code elements. The object-oriented nature of the class is what gives it its real power. As you look through the code, I give suggestions on areas you could improve the code or ways to extend the class.

## Overall Strategy

The SuperHTML object is a class about building a complete XHTML page. One instance of the class represents a page under construction. A few methods are used to define the general structure (buildTop(), buildBottom(), startForm(), and so on). Most of the methods are used to add a particular XHTML element to the page. There are methods for most of the common HTML structures. For example, you can use h1("my headline"); to create a level one headline containing the text "my headline." There are similar functions for easily creating lists, tables, form elements, and more.

In addition to the functions that immediately add these elements to the page, there are variations that build the construct and return it as a string. These are useful if you want to see what code the function will create, but you don't want it added directly to the page under construction. All these functions begin with g (for "get") so in addition to a textBox() method that automatically adds a text box to the page, there's a gTextBox() method that returns the code used to build the text box.

The g functions are useful if you want to nest elements, like this:

```
$s->tag("div".
$s->gTag("p", "hi there");
```

This code will produce a paragraph tag inside a div.

Finally, the getPage() method returns a big string containing the entire page. Generally you'll call this method last, and use it to display your page or save it to a file.

The class file is meant to be included in other programs, so I stripped it of all unnecessary HTML and PHP code. The only thing in the file is the class definition.

```
<?php
// SuperHTML Class Def
// Andy Harris
// PHP / MySQL Programming for the Absolute Beginner
// 3rd Ed. (Now XHTML strict compliant)
class SuperHTML{

//properties
var $title;
var $thePage;
```

You might be surprised that the entire SuperHTML class has only two properties. It could have a lot more, but I didn't need them to get the basic functionality I wanted. The title property holds the page title, which appears as both the title and a level-one headline. The thePage property is special, because it is a string variable that contains all the code for the resulting HTML output.

## Creating the Constructor

You might expect a complex object to have an involved constructor, but it isn't necessarily so.

```
function __construct($title = "Super HTML"){
//constructor
$this->setTitle($title);
} // end constructor
```

The constructor copies a temporary title value over to the title property using the currently undefined setTitle() method.

## Manipulating Properties

You would expect to find access methods for the properties, and SuperHTML has a few. There is a setTitle(), a getTitle(), and a getPage() method. However, there's no explicit setPage() method because I intend for the programmer to build the page incrementally through all the other methods.

```
function getTitle(){
return $this->title;
} // end getTitle
```

```
function setTitle($title){
$this->title = $title;
} // end setTitle
```

```
function getPage(){
return $this->thePage;
} // end getPage
```

Each of these methods is simplistic. You could improve them by checking for possible illegal values or adding default values.

## Adding Text

The SuperHTML program doesn't print anything. All it ever does is create a big string (`thePage`) and allow a programmer to retrieve that page.

The `addText()` function adds to the end of `$thePage` whatever input is fed it, along with a trailing newline character. Like most of the functions in the class, a `g` version returns the value with a newline but doesn't write anything to `$thePage`.

The `gAddText()` method isn't necessary, but I included it for completeness.

```
function addText($content){
//given any text (including HTML markup)
//adds the text to the page
$this->thePage .= $content;
$this->thePage .= "\n";
} // end addText
```

```
function gAddText($content){
//given any text (including HTML markup)
//returns the text
$temp= $content;
$temp .= "\n";
return $temp;
} // end addText
```

## Building the Top of the Page

The top of almost every web page I make is nearly identical, so I wanted a function to automatically build that stuff for me. The `buildTop()` method takes a multi-line string of all my favorite page-beginning code and adds it to the page using the `addText()` method.

```
function buildTop(){
$cssfile = str_replace(" ", "-", $this->title);
$temp = <<<HERE
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
```
