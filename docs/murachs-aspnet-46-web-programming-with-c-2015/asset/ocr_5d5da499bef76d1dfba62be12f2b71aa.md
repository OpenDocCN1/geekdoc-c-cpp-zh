The last rule set is for the control with lblFutureValue as its id. That's the label control that is used to display the Future Value result when the user clicks the Calculate button. This rule set provides a left margin for the label and sets the text in the label to bold.

# How to ensure cross-browser compatibility

If you want your web application to be used by as many visitors as possible, you need to make sure that your web pages are compatible with as many browsers as possible. That's known as cross-browser compatibility. That means you should test your applications on as many browsers as possible, including the five browsers summarized in figure 3-10. This table shows the variance in the levels of HTML5 compatibility for these browsers, which is significant.

Today, all modern browsers support the HTML5 semantic elements, so you shouldn't have any problems with those browsers. It's the older browsers that you may need to be concerned about, especially IE8 because it still represents a small portion of the market. That's why this figure presents a workaround for making your applications work with older browsers.

This workaround is a JavaScript shiv that ensures that the HTML5 elements will work with older browsers. To implement it, you code the first script element shown in this figure within the head element for a page. This shiv loads a JavaScript file into the web page that provides HTML5 compatibility for older browsers.

While you're learning, you won't need to test your web pages on old browsers. That's why the HTML5 shiv isn't used by any of the applications in this book. For production applications, though, you usually do need to provide for compatibility with older browsers. This is particularly true if you need to support IE, as even the newer versions of IE don't support the HTML5 main element.

For this book, you should test all of your applications on Internet Explorer as well as one other browser, like Chrome or Firefox. That will be an adequate test of browser compatibility. In contrast, you should test production applications on all five of the browsers, including the older versions of these browsers that are still in use.

Just so you're aware of it, this figure also shows how to use the normalize.css style sheet to fix minor differences between browsers. To do that, you download the style sheet and include it as the first style sheet for all of your web pages. In this book, though, it isn't used for any of the applications so you might see some occasional variations between browsers. In that case, you may want to try using this style sheet to see whether it resolves the variations.