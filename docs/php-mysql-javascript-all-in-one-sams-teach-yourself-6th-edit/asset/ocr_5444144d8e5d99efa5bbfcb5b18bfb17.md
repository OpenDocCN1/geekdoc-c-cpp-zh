# Q&A

Q. Can I use more than one third-party library in the same script?

A. Yes, in theory: If the libraries are well written and designed not to interfere with each other, there should be no problem with combining them. In practice, this will depend on the libraries you need and how they were written, but many JavaScript libraries can be used together or will include a warning about incompatibilities. For example, $ is an alias for jQuery, so if you are using other libraries that use $ as an alias, you should call jQuery.noConflict() in your scripts and replace all uses of $( with jQuery(). You can learn more at http://learn.jquery.com/using-jquery-core/avoid-conflicts-other-libraries/.

Q. This chapter was short, but isn't jQuery huge?

A. Remarkably, even though jQuery is very powerful, it is not in fact a huge codebase, nor is it particularly unwieldy. Clocking in at 10,000 lines of code or so, and around 275KB (when not minimized), it's definitely bigger than a web page, that's for sure! But it is true that packed into those 10,000 lines of code are many features we have not discussed here. We will talk a little more about the jQuery UI library in the next chapter, but even that is not sufficient to cover everything you might find in the technical documentation at http://api.jquery.com/ or in the more user-friendly documentation and tutorials site at http://learn.jquery.com/.

# Workshop

The Workshop contains quiz questions and exercises to help you solidify your understanding of the material covered. Test your knowledge of JavaScript libraries by answering the following questions. Try to answer all questions before looking at the “Answers” section that follows.

# Quiz

+   1. How could you select all page elements having a class of sidebar?

+   A. $(".sidebar")

+   B. $("class: sidebar")

+   C. $("#sidebar")

+   2. The expression $("p:first").show() does what, exactly?

+   A. Displays <p> elements before displaying any other elements

+   B. Makes the first <p> element on the page visible

+   C. Makes the first line of all <p> elements visible