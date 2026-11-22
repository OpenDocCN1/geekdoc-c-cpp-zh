| Tag/Attributes | Function |
| :--- | :--- |
| **Tag** | |
| `<link>` | Links to an external style sheet (or other document type). Used in the `<head>` section of the document. |
| **Attributes** | |
| `href="url"` | The address of the style sheet. |
| `type="contenttype"` | The Internet content type. (Always "text/css" for a CSS style sheet.) |
| `rel="stylesheet"` | The relationship to a referenced document. (Always "stylesheet" for style sheets.) |
| **Tag** | |
| `<span>...</span>` | Does nothing but provide a place to put style or other attributes. (Similar to `<div>...</div>`, but does not cause a line break.) |
| **Attribute** | |
| `style="style"` | Includes inline style specifications. (Can be used in `<span>`, `<div>`, `<body>`, and most other HTML tags.) |

# # Q&A

Q. I've created a web page, but when I open the file in my web browser, I see all the text, including the HTML tags. Sometimes I even see weird gobbledegook characters at the top of the page. What did I do wrong?

A. You didn't save the file as plain text. Try saving the file again, being careful to save it as Text Only or ASCII Text. If you can't quite figure out how to get your word processor to do that, don't stress. Just type your HTML files in Notepad or TextEdit instead, and everything should work just fine. (Also, always make sure that the filename of your web page ends in .html or .html.

Q. I've seen web pages on the Internet that don't have <!DOCTYPE> or <html> tags at the beginning. You said pages always have to start with these tags. What's the deal?

A. Many web browsers will forgive you if you forget to include the <!DOCTYPE> or <html> tag and will display the page correctly anyway. However, it's a very good idea to include it because some software does need it to identify the page as valid HTML. Besides, you want your pages to be bona fide HTML pages so that they conform to the latest web standards.