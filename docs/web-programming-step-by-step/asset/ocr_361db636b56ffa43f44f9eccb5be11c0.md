| Code | Meaning |
| --- | --- |
| 200 | OK |
| 301-303 | The page has moved (temporarily or permanently) |
| 403 | You are forbidden to access this page |
| 404 | Page not found |
| 500 | The server experienced an internal error |

# Table 1.2 Common HTTP status codes

The error code doesn't show up on the screen in our telnet example above, but if an error code other than 200 (OK) comes back, your browser will display an error message, as shown in Figure 1.3.

![](bbox=[0.16, 0.3, 0.83, 0.47])

# Figure 1.3 HTTP error 404 in browser

Some web sites display elaborate or funny error messages on 404 Not Found errors, such as homestarrunner.com. Try going to that site and typing in a bogus page URL, and see what happens.

# MIME Types

There are many types of data that are transmitted over the Internet, including text, images, audio, video, and more. Many web protocols categorize each type of data using a two-part identifier called a MIME type (or Internet media type). Every MIME type consists of a broad category type and a subtype separated by a slash / character. For example, the MIME type image/jpeg represents JPEG images, usually stored in .jpg files.

Table 1.3 lists several common MIME types. More complete lists of MIME types can be found in the References section of this chapter. You do not need to know about MIME types to do basic web programming, but occasionally you will need to specify a resource's MIME type in order to access it. For example, when we link web pages to style information and script code, we will specify the MIME types for the CSS and JavaScript languages.