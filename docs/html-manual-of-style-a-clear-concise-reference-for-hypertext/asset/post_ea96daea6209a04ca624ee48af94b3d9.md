
```
</body>
</html>
```

How Example 2.24 will be displayed, or if it will be displayed, depends on your browser. Figure 2.24 shows how the video is displayed using Google's Chrome browser.

![](img/0ebe22efbc8b3f8cbe6a83ceaf542486_107_0.png)

Figure 2.24: Google Chrome's built-in video player with controls enabled

Alternatively, the source of the video or audio data can be provided in a source element that can have a type attribute to identify specific media formats and encodings. If used, the source element must be a direct child of the video element and come before any fallback content. For example:

```
<video autoplay controls>
<source src="flick.mp4"
type="video/mp4; codecs="avc1.42E01E, mp4a.40.2"/>
<!-- fall-back content -->
</video>
```

A discussion of the various types and encodings of audio and video data is beyond the scope of this book. The W3C's draft HTML5 specification has a list of the supported media type values and corresponding source elements. It is reproduced here:

- 4. http://dev.w3.org/html5/spec/Overview.html#the-source-element

- H.264 Simple baseline profile video (main and extended video-compatible) level 3 and Low-Complexity AAC audio in MP4 container

  ```
  <source src="video.mp4" type='video/mp4; codecs="avc1.42E01E, mp4a.40.2"' />
  ```

- H.264 Extended profile video (baseline-compatible) level 3 and Low-Complexity AAC audio in MP4 container

  ```
  <source src="video.mp4" type='video/mp4; codecs="avc1.58A01E, mp4a.40.2"' />
  ```

- H.264 Main profile video level 3 and Low-Complexity AAC audio in MP4 container

  ```
  <source src="video.mp4" type='video/mp4; codecs="avc1.4D401E, mp4a.40.2"' />
  ```

- H.264 High profile video (incompatible with main, baseline, or extended profiles) level 3 and Low-Complexity AAC audio in MP4 container

  ```
  <source src="video.mp4" type='video/mp4; codecs="avc1.64001E, mp4a.40.2"' />
  ```

- MPEG-4 Visual Simple Profile Level 0 video and Low-Complexity AAC audio in MP4 container

  ```
  <source src="video.mp4" type='video/mp4; codecs="mp4v.20.8, mp4a.40.2"' />
  ```

- MPEG-4 Advanced Simple Profile Level 0 video and Low-Complexity AAC audio in MP4 container

  ```
  <source src="video.mp4" type='video/mp4; codecs="mp4v.20.240, mp4a.40.2"' />
  ```

- MPEG-4 Visual Simple Profile Level 0 video and AMR audio in 3GPP container

  ```
  <source src="video.3gp" type='video/3gpp; codecs="mp4v.20.8, samr"' />
  ```

- Theora video and Vorbis audio in Ogg container

  ```
  <source src='video.ogv' type='video/ogg; codecs="theora, vorbis"'/>
  ```

- Theora video and Speex audio in Ogg container

  ```
  <source src='video.ogv' type='video/ogg; codecs="theora, speex"'/>
  ```

- Vorbis audio alone in Ogg container

  ```
  <source src='audio.ogg' type='audio/ogg; codecs=vorbis'/>
  ```

- Speex audio alone in Ogg container

  ```
  <source src='audio.spx' type='audio/ogg; codecs=speex'/>
  ```

- FLAC audio alone in Ogg container

  ```
  <source src='audio.oga' type='audio/ogg; codecs=flac'/>
  ```

- Dirac video and Vorbis audio in Ogg container

  ```
  <source src='video.ogv' type='video/ogg; codecs="dirac, vorbis"'/>
  ```

- Theora video and Vorbis audio in Matroska container

  ```
  <source src='video.mkv' type='video/x-matroska; codecs="theora, vorbis"'/>
  ```

## INPUT FORMS

Isn't it great that the Web not only gives us information but can take it from us as well? Since its early days, HTML has been able to accept user input using forms with well-defined input field types and controls. This forward-looking addition to HTML had the effect of establishing websites as more than hyperlinked collections of documents—a website can be an application!

In HTML5, a form is a block element that serves as a container for collections of input elements and controls. A form can contain any other markup and content, with the exception of another form element. Although multiple forms can exist on the same web page, the most common approach is to have a single form on a page that submits the user's input to a server-side CGI program. The CGI program then returns a page that acknowledges the submission or reports an error to the user. The CGI program is also responsible for doing something with the user's input, such as performing calculations, updating databases, or emailing the information to someone. It is beyond the scope of this book to teach CGI or database programming. However, there are free CGI programs to format and email the user's input.

The form element has two important attributes: action and method. The action attribute's value is the URL of the server resource that is sent the form's contents appended to the HTTP request the browser generates upon form submission. The method attribute tells the browser how to send that input. If it has the value "post", the browser adds to the HTTP request header a name-value pair for each input field. If the method attribute has the value "get", the browser appends the name=value pairs to the end of the URL in the action attribute. Most CGI scripts are written to accept post requests. Some CGI scripts also accept get requests, but some reject get requests as a security precaution. A typical form element looks something like this:

```
<form method="post" action="/cgi-bin/save_info.cgi">...</form>
```

The action attribute's value is a URL, and that can be a "mailto" URL such as this:

```
<form method="post" action="mailto:info@example.com">...</form>
```

In this case, when the form is submitted, the browser opens a new email message using the user's email program with the name=value pairs in the body of the message.

The children of the form element create text input fields, selection menus, checkboxes, radio buttons, and submit and reset buttons. For historical reasons, most of this functionality is implemented through the input element and the particular form depends on the value of its type attribute.

If an input element has a type attribute with the value "text", it creates a single line input field. This code, for example:

```
<input type="text" name="fullname" size="60"/>
```

creates an input field 60 characters wide. A browser accepts more than this number of characters typed into the field unless the input tag also includes a maxlength attribute. Adding a maxlength attribute is a good idea just in case the server-side CGI script neglects to check the input rigorously enough.

An input element with "text" as the value of the type attribute accepts any text string that does not contain a line break. Other type attribute values create text input fields with restrictions on what the user can enter:

- url: The input must be a valid URL, complete with protocol and hostname parts.
- email: The input must represent an email address or a comma-separated list of email addresses.
- password: The input is treated as a text field, but the user's input is obscured as it is entered.
- number: The input must represent an integer or a real number.

However, the default type for the input element is text, so if the type attribute is missing or its value is unrecognized, the browser just creates an ordinary text input field. Therefore, although having these nice built-in types is convenient, you cannot rely on pre-HTML5 browsers to do the input checking for you.

Example 2.25 shows the use of text input fields in a simple form. The required attribute is added to some of the input elements to prevent the user from leaving those fields blank. The value attribute is used to initialize the field requesting a URL and to indicate to the user that a full web address is being requested. Most elements within a form permit the use of a value attribute to set an initial value for the field.

Within the form element, there must be some provision for users to submit their entries. This is usually provided by an input element with the type attribute's value set to submit, which creates a button. Likewise, an input element with the type attribute's value set to reset gives the user a button that clears all entries from the form's fields and starts over.

### Example 2.25: A simple form with input elements

```
<!DOCTYPE html>
<html>
<head><title>Example 2.25</title></head>
<body style="padding: 0px 36px;">
```
