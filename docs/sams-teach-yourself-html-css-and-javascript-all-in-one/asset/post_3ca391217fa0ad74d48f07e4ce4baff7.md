
## LISTING 12.3 Continued

```
#left-side {
    position: relative;
    float: left;
    width: 200px;
    background-color: #52f471;
    right: 200px;
    margin-left: 100%;
    padding-bottom: 2000px;
    margin-bottom: -2000px;
}
#right-side {
    position: relative;
    float: left;
    width: 125px;
    background-color: #f452d5;
    margin-right: 125px;
    padding-bottom: 2000px;
    margin-bottom: -2000px;
}
#content-area {
    position: relative;
    float: left;
    background-color: #ffffff;
    width: 100%;
    padding-bottom: 2000px;
    margin-bottom: -2000px;
}
#left-side ul {
    list-style: none;
    margin: 12px 0px 0px 12px;
    padding: 0px;
}
#left-side li a:link, #nav li a:visited {
    font-size: 12pt;
    font-weight: bold;
    padding: 3px 0px 3px 3px;
    color: #000000;
    text-decoration: none;
    display: block;
}
#left-side li a:hover, #nav li a:active {
    font-size: 12pt;
    font-weight: bold;
    padding: 3px 0px 3px 3px;
    color: #ffffff;
    text-decoration: none;
    display: block;
}
```

## Summary

In this chapter, you saw some practical examples of the three main types of layouts: fixed, liquid, and a fixed/liquid hybrid. In the third section of the chapter, you saw an extended example that took you through the process bit-by-bit for creating a fixed/liquid hybrid layout in which the HTML and CSS all validate properly. Remember, the most important part of creating a layout is figuring out the sections of content you think you might need to account for in the design.

## Q&A

Q. I've heard about something called an *elastic layout*. How is that different from the liquid layout?

A. An *elastic layout* is a layout whose content areas resize when the user resizes the text. Elastic layouts use *ems*, which are inherently proportional to text and font size. An em is a typographical unit of measurement equal to the point size of the current font. When ems are used in an elastic layout, if a user forces the text size to increase or decrease in size by pressing Ctrl and using the mouse scroll wheel, the areas containing the text increase or decrease proportionally. Elastic layouts are very difficult to achieve and are more commonly found in portfolios rather than actual practice due to the number of hours involved in perfecting them.

Q. You've spent a lot of time talking about liquid layouts or hybrid layouts. Are they better than a purely fixed layout?

A. “Better” is a subjective term; in this book, the concern is with standards-compliant code. Most designers will tell you that liquid layouts take longer to create (and perfect), but the usability enhancements are worth it. When might the time not be worth it? If your client does not have an opinion and if they are paying you a flat rate rather than an hourly rate, then it might not be worth it. In that case, you are working only to show-case your own skills—that might be worth it to you, however.

## Workshop

The workshop contains quiz questions and activities to help you solidify your understanding of the material covered. Try to answer all questions before looking at the “Answers” section that follows.

## Quiz

- 1. Which is the best layout to use, in general: fixed, liquid, or a hybrid?
- 2. Can you position a fixed layout anywhere on the page?
- 3. What does min-width do?

## Answers

- 1. This was a trick question; there is no "best" layout. It depends on your content and the needs of your audience.

- 2. Sure. Although most fixed layouts are flush-left or centered, you could assign a fixed position on an XY axis where you could place a <div> that contains all the other layout <div>s.

- 3. The min-width property sets the minimum width of an element, not including padding, borders, or margins.

## Exercises

- Figure 12.13 shows the finished fixed/liquid hybrid layout, but notice there are a few areas for improvement. There isn't any space around the text in the right-side column, there aren't any margins between the body text and either column, the footer strip is a little sparse, and so on. Take some time to fix up these design elements.

- After you've added margin or padding as appropriate in the first exercise, spruce up this page with a horizontal navigation strip and fancier vertical navigation based on what you learned in Chapter 11, "Using CSS to Do More with Lists, Text, and Navigation."

This page intentionally left blank

## CHAPTER 13

### Understanding Dynamic Websites

The term *dynamic* means something active or something that motivates another to become active.

When talking about websites, a dynamic website is one that incorporates interactivity into its functionality and design, but also motivates a user to take an action—read more, purchase a product, and so on. In this chapter, you’ll learn a little bit about the different types of interactivity that can make a site dynamic (including information about both server-side and client-side scripting (as well as some practical examples of the latter, leading to the all the remaining chapters in this book that are specifically geared toward programming with JavaScript).

You’ve had a brief introduction to client-side scripting in Chapter 4, “Understanding JavaScript,” and you used a little of it in Chapter 11, “Using CSS to Do More with Lists, Text, and Navigation,” when you used event attributes and JavaScript to change the styles of particular elements—that is called manipulating the Document Object Model (DOM). You will do a bit more of that type of manipulation in this chapter before attacking the language with gusto in the following chapters.

### WHAT YOU’LL LEARN IN THIS CHAPTER:

- How to conceptualize different types of dynamic content
- Basic information about other dynamic scripting languages
- A refresher for including JavaScript in your HTML
- How to display randomized text with JavaScript
- How to change images using JavaScript and user events

## Understanding the Different Types of Scripting

In web development, there are two different types of scripting: server-side and client-side. Server-side scripting is beyond the scope of this book, although not too far beyond. In fact, *Sams Teach Yourself PHP, MySQL and Apache All in One* is a natural extension of this book—in my not-so-humble opinion of it (as its author).

NOTE
Despite its name, JavaScript is not a derivation or any other close relative to the object-oriented programming language called Java. Released by Sun Microsystems in 1995, Java is very closely related to the server-side scripting language JSP. JavaScript was created by Netscape Communications, also in 1995, and given the name to indicate a similarity in appearance to Java but not a direct connection with it.

Server-side scripting refers to scripts that run on the web server, which then sends results to your web browser. If you have ever submitted a form at a website, which includes using a search engine, you have experienced the results of a server-side script. Popular server-side scripting languages include the following (to learn more, visit the websites listed here):

- PHP (PHP: Hypertext Preprocessor)—http://www.php.net/
- JSP (Java Server Pages)—http://java.sun.com/products/jsp/
- ASP (Active Server Pages)—http://www.asp.net/
- Perl—http://www.perl.org/
- Python—http://www.python.org/
- Ruby—http://www.ruby-lang.org/

On the other hand, client-side scripting refers to scripts that run within your web browser; there is no interaction with a web server in order for the scripts to run. The most popular client-side scripting language, by far, is JavaScript. For several years, research has shown that more than 93% of all web browsers have JavaScript enabled.

Another client-side scripting language is Microsoft's VBScript (Visual Basic Scripting Edition). This language is only available with Microsoft Internet Explorer web browser, and therefore, it should not be used unless you are sure that users will access your site with that web browser (such as in a closed corporate environment).

## Including JavaScript in HTML

Much of this chapter is a refresher from Chapter 4; I thought it would be a good idea to revisit some of the basics of JavaScript after the HTML and CSS chapters and before the heavy-duty client-side application programming begins.

If you recall, JavaScript code can live in one of two places within your files:

- In its own file with a .js extension
- Directly in your HTML files

External files are often used for script libraries (code you can reuse throughout many pages), whereas code appearing directly in the HTML files tends to achieve functionality specific to those individual pages. Regardless of where your JavaScript lives, your browser learns of its existence through the use of the <script></script> tag pair.
