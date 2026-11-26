
## Q&A

Q. If I use JavaScript to add validation and other features to my form, can users with non-JavaScript browsers still use my form?

A. Yes, if you're careful. Be sure to use a Submit button rather than the submit action. Also, the server-side script might receive nonvalidated data, so be sure to include the same validation in the CGI script. Non-JavaScript users will be able to use the form, but won't receive instant feedback about their errors.

Q. Is there any way to create a large number of text fields without dealing with different names for all of them?

A. Yes. If you use the same name for several elements in the form, their objects will form an array. For example, if you defined 20 text fields with the name member, you could refer to them as member[0] through member[19]. This also works with other types of form elements.

Q. Is there a way to place the cursor on a particular field when the form is loaded or after my validation routine displays an error message?

A. Yes. You can use the field's focus() method to send the cursor there. To do this when the page loads, you can use the onLoad method in the <body> tag. However, there is no way to place the cursor in a particular position within the field.

## Workshop

The workshop contains quiz questions and activities to help you solidify your understanding of the material covered. Try to answer all questions before looking at the “Answers” section that follows.

## Quiz

- 1. What HTML code would you use to create a guestbook form that asks someone for his name and gender? Assume that you have a form-processing script set up at /scripts/formscript and that you need to include the following hidden input element to tell the script where to send the form results: `<input type="hidden" name="mailto" value="you@yoursite.com" />`

- 2. If you created an image named submit.gif, how would you use it as the Submit button for the form you created in Question 1?

- 3. Which of these attributes of a <form> tag determines where the data will be sent?
  - a. action
  - b. method
  - c. name

- 4. Where do you place the onsubmit event handler to validate a form?
  - a. In the <body> tag
  - b. In the <form> tag
  - c. In the <input /> tag for the Submit button

## Answers

- 1. You would use HTML code similar to the following (with the appropriate DOCTYPE and other structural markup, of course):
```html
<form name="form" method="post" action="/scripts/formscript.php">
<input type="hidden" name="mailto" value="you@yoursite.com" />
<p>Your Name: <input type="text" name="name" size="50" /></p>
<p>Your Gender:
<input type="radio" name="gender" value="male" /> male
<input type="radio" name="gender" value="female" /> female
<input type="radio" name="gender" value="mind your business" /> mind your business </p>
<p><input type="submit" value="Submit Form" /></p>
</form>
```

- 2. Replace the following code:
```html
<input type="submit" value="Submit Form" />
```
with this code:
```html
<input type="image" src="submit.gif" />
```

- 3. a. The action attribute determines where the data is sent.

- 4. b. You place the onsubmit event handler in the <form> tag.

## Exercises

- Create a form using all the different types of input elements and selection lists to make sure you understand how each of them works.
- Change the validate function in Listing 26.4 so that after a message is displayed indicating that a field is wrong, the cursor is moved to that field. (Use the focus method for the appropriate form element.)
- Add a text field to the form in Listing 26.4 for an email address. Add a feature to the validate function that verifies that the email address is at least five characters and that it contains the @ symbol.
- Investigate the form-handling options at your web-hosting provider and use a script made available to you by the web-hosting provider to process the form you created in the previous exercise.

## CHAPTER 27
Organizing and Managing a Website

The bulk of this book has led you through the design and creation of your own web content, from text to graphics and multimedia, as well as the implementation of basic JavaScript functionality for enhanced user interaction. Along the way I’ve noted some of the ways you can think about the lifecycle of that content, but in this chapter you’ll learn how to look at your work as a whole.

This chapter shows you how to think about organizing and presenting multiple web pages so that visitors will be able to navigate among them without confusion. You’ll also learn about ways to make your website memorable enough to visit again and again. Web developers use the term sticky to describe pages that people don’t want to leave. Hopefully this chapter will help you to make your websites downright gooey!

Because websites can be (and usually should be) updated frequently, it’s essential to create pages that can be easily maintained. This chapter shows you how to add comments and other documentation to your pages so that you—or anyone else on your staff—can understand and modify your pages, and also introduces you to version control so that you can innovate individually or as part of a team without overwriting work that you might want to save.

### WHAT YOU'LL LEARN IN THIS CHAPTER:

- How to determine when one page is enough to handle all your content
- How to organize a simple site
- How to organize a larger site
- How to write maintainable code
- How to get started with version control

### Evaluating Your Organization

By this point in the book, you should have enough HTML, CSS, and JavaScript knowledge to produce most of your website. You probably have created a number of pages already and perhaps even published them online. As you read this chapter, think about how your pages are organized now and how you can improve that organization. Have you used comments in your HTML and JavaScript or created a document showing your organization for future website maintainers? If not, this would be a good time to start. Along the way, don't be surprised if you decide to do a redesign that involves changing almost all of your pages—the results are likely to be well worth the effort!

### When One Page Is Enough

Building and organizing an attractive and effective website doesn't always need to be a complex task. If you are creating a web presence for a single entity (such as a local event) that requires only a brief amount of very specific information, you can effectively present that information on a single page without a lot of flashy graphics. In fact, there are several positive features to a single-page web presence:

- All the information on the site downloads quicker than on more extensive sites.
- The whole site can be printed on paper with a single print command, even if it is several paper pages long.
- Visitors can easily save the site on their hard drives for future reference, especially if it uses a minimum of graphics.
- Links between different parts of the same page usually respond more quickly than links to other pages.

Figure 27.1 shows the first part of a web page that serves its intended audience better as a single lengthy page than it would as a multipage site. The page begins, as most introductory pages should, with a succinct explanation of what the page is about and who would want to read it. A detailed table of contents allows visitors to skip directly to the reference material in which they are most interested. It contains about eight paper pages worth of text explaining how to begin the process of buying a house—something a visitor might think about printing out and reading later, perhaps while also taking notes.

![](img/dc3540d1870e97001a88e6a215b15714_547_0.png)

FIGURE 27.1 A good table of contents can make a lengthy page easy to navigate.

As Figure 27.2 shows, each short section of the page is followed by a link leading back to the table of contents, so navigating around the page feels much the same as navigating around a multipage site. Because the contents of the page are intended as a handy reference, visitors will definitely prefer the convenience of bookmarking or saving a single page instead of several separate pages.

![](img/dc3540d1870e97001a88e6a215b15714_547_1.png)

FIGURE 27.2 Always provide a link back to the table of contents after each section of a long web page.
